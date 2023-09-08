## Domain Events

```typescript
const messageAddedToConversation = createDomainEvent('conversation/message/added');
```

## Entities

```typescript
import { getAllUserIds, entityAdapter as conversationAdapter } from '../slices/conversation'; // getAllUserIds is a selector
import { messageAdapter } from '../slices/message';

const message = createEntity({
    name: 'message',
    plural: 'messages',
    selectors: messageAdapter.getSelectors(state => state.messages),
    mutators: messageAdapter
});

const conversation = createAggregate({
    root: createEntity({
        name: 'conversation',
        plural: 'conversations',
        actions: {
        addMessage: async (sender: User, messageContent: MessageContent, entityAPI) => {
                const id = generateId(sender, message);
                const payload = {
                    id,
                    conversationId: entityAPI.entity().id,
                    senderId: sender.id,
                    messageContent
                };

                // lets the underlying Redux Toolkit's EntityAdapter handle persistence to the store
                entityAPI.dispatch(entityAPI.messages.addOne(payload));

                // let the rest of the system know we have a new message in a conversation by a sender
                entityAPI.dispatch(messageAddedToConversation(id, entityAPI.entity().id, sender.id));
            }
        },
        selectors: {
            ...conversationAdapter.getSelectors(state => state.conversations),
            getAllUserIds
        },
        mutators: conversationAdapter
    },
    entities: [ message ]
});
```

## Domain Services

```typescript
const addMessageToConversation = createService(
  'conversation/message/add',
  async (senderId: number, conversationId: number, messageContent: MessageContent, serviceAPI) => {
    // if conversation does not exist in redux store, throws exception
    const conversation = serviceAPI.conversations.selectById(conversationId);

    // if user does not exist in redux store, throws exception
    const sender = serviceAPI.users.selectById(senderId);

    // let the entity handle the dirty work
    serviceAPI.dispatch(conversation.addMessage(sender, messageContent));
  }
);
```

## Application Services

```typescript
// Application Service for adding a message to a conversation and notifying users
const addMessageAndNotifyUsers = createApplicationService(
'conversation/message/addAndNotifyUsers',
    // All domain events are queued instead of being dispatched when this function is running
    async (senderId: number, conversationId: number, messageContent: MessageContent, serviceAPI) => {
        // Use the domain service to add a message
        await serviceAPI.dispatch(addMessageToConversation(senderId, conversationId, messageContent));

        const conversation = serviceAPI.conversations.selectById(conversationId);

        // Fetch the IDs of all users involved in this conversation
        const allUserIds = conversation.getAllUserIds();

        // Uses the domain service to notify users
        await serviceAPI.dispatch(notifyUsers(allUserIds, `New message in conversation ${conversationId}`));
        // If we made it to this point, the queued up domain events will be dispatched as a batch here.
    }
);
  

/* the above is same as:
const addMessageAndNotifyUsers = createService(
    'conversation/message/addAndNotifyUsers',
    async (senderId: number, conversationId: number, messageContent: MessageContent, serviceAPI) => {
    
        // from this point on, domain events are recorded but not dispatched
        // until the transaction is committed.
        const transaction = serviceAPI.startTransaction(error => {
            // custom rollback logic
        );

        try {
            // Use the domain service to add a message
            await serviceAPI.dispatch(addMessageToConversation(senderId, conversationId, messageContent));

            const conversation = serviceAPI.conversations.selectById(conversationId);

            // Fetch the IDs of all users involved in this conversation
            const allUserIds = conversation.getAllUserIds();

            // Uses the domain service to notify users
            await serviceAPI.dispatch(notifyUsers(allUserIds, `New message in conversation ${conversationId}`));

            // Commit the transaction. All domain events are dispatched here
            transaction.commit();
        } catch (error) {
            // Rollback and report the error
            transaction.rollback(error);
            serviceAPI.dispatch(serviceAPI.error(error));
        }
    }
);*/


```