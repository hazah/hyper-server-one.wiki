## Domain Events

```typescript
const messageAddedToConversation = createDomainEvent('conversation/message/added');
```

## Entities

```typescript
import { getAllUserIds } from '../slices/conversation'; // getAllUserIds is a selector

const conversation = createEntity({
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
        getAllUserIds
    }
});
```

## Domain Services

```typescript
const addMessageToConversation = createService(
  'conversation/message/add',
  async (senderId: number, conversationId: number, messageContent: MessageContent, serviceAPI) => {
    // if conversation does not exist in redux store, throws exception
    const conversation = serviceAPI.conversations.factory.create(
        serviceAPI.conversations.repository.selectById(conversationId)
    );

    // if user does not exist in redux store, throws exception
    const sender = serviceAPI.users.factory.create(
        serviceAPI.users.repository.selectById(senderId)
    );

    // let the entity handle the dirty work
    serviceAPI.dispatch(conversation.addMessage(sender, messageContent));
  }
);
```

## Application Services

```typescript
// Application Service for adding a message to a conversation and notifying users
const addMessageAndNotifyUsers = createService(
  'conversation/message/addAndNotify',
  async (senderId: number, conversationId: number, messageContent: MessageContent, serviceAPI) => {
    
    // from this point on, domain events are recorded until the
    // transaction is committed.
    const transaction = serviceAPI.startTransaction((error) => {
        // custom rollback logic
    );

    try {
        // Use the domain service to add a message
        serviceAPI.dispatch(addMessageToConversation(senderId, conversationId, messageContent));

        const conversation = serviceAPI.conversations.factory.create(
            serviceAPI.conversations.repository.selectById(conversationId)
        );
        // Fetch the IDs of all users involved in this conversation
        const allUserIds = conversation.getAllUserIds();

        // Use some method to notify all the users
        allUserIds.forEach(userId => {
            // uses the domain service to notify users
            serviceAPI.dispatch(notifyUser(userId, `New message in conversation ${conversationId}`));
        });

        // Commit the transaction
        serviceAPI.commitTransaction(transaction);

    } catch (error) {
      // Rollback and report the error
      serviceAPI.rollbackTransaction(transaction, error);
      serviceAPI.dispatch(serviceAPI.error(error));
    }
  }
);


```