## Domain Events

```typescript
const messageAddedToConversation = createDomainEvent('conversation/message/added');
```

## Values

```typescript

const messageContent = createValue({
    name: 'message/content',
    value: {
        text: 'string'
    }
});

```

## Policies

```typescript

const canAddMessageToConversation = createPolicy(
    'canAddMessageToConversation',
    (sender, conversation, policyAPI) => {
        return conversation.participants.selectById(sender.id);
    }
);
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
    belongsTo: {
        conversation,
        sender: user
    }
    state: {
        messageContent
    }
});

const conversation = createAggregate({
    root: createEntity({
        name: 'conversation',
        plural: 'conversations',
        actions: {
        addMessage: async (sender, messageContent, entityAPI) => {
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
        mutators: conversationAdapter,
        hasMany: {
            messages,
            participants: user
        }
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

    // check with our policy. It will throw if the predicate returns false.
    serviceAPI.dispatch(canAddMessageToConversation(sender, conversation));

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

## Event Listeners/Sagas

```typescript
import { createEventHandler } from 'your-event-handler-library'; // Replace with the actual import
import { messageAddedToConversation } from './domain-events'; // Assuming you've defined this domain event

const handleMessageAdded = createEventHandler({
  event: messageAddedToConversation,
  handler: async (event, handlerAPI) => {
    console.log(`Handling event: ${event.type}`);
    
    // Logging details about the message added
    const { messageId, conversationId, senderId } = event.payload;
    console.log(`Message ID: ${messageId}, Conversation ID: ${conversationId}, Sender ID: ${senderId}`);

    // Cancel any other running handlers if needed
    handlerAPI.cancelActiveHandlers();
    
    // Use condition to wait for some other action or state change
    if (await handlerAPI.condition(matchSomeOtherActionOrState)) {
      // Perform some action based on the condition being met
      handlerAPI.dispatch(someOtherAction(additionalData));
    }

    // You could also spawn "child tasks" as described in the original listenerMiddleware
    const task = handlerAPI.fork(async (forkAPI) => {
      await forkAPI.delay(5);
      return 42;
    });

    const result = await task.result;
    if (result.status === 'ok') {
      console.log('Child succeeded: ', result.value);
    }
  },
});
```