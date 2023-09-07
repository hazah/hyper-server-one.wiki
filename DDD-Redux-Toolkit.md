## Domain Events

```typescript
const messageAddedToConversation = createDomainEvent('conversation/message/added');
```

## Entities

```typescript
const conversation = createEntity({
    name: 'conversation',
    plural: 'conversations',
    actions: {
        addMessage: async (sender: User, messageContent: MessageContent, entityAPI) => {
            const id = generateId(sender, message);
            const payload = {
                id,
                conversationId: entityAPI.entity.id,
                senderId: sender.id,
                messageContent
            };

            // lets the underlying Redux Toolkit's EntityAdapter handle persistence to the store
            entityAPI.dispatch(entityAPI.messages.addOne(payload));

            // let the rest of the system know we have a new message in a conversation by a sender
            entityAPI.dispatch(messageAddedToConversation(id, entityAPI.entity.id, sender.id));
        }
    }
});
```

## Application Services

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

    // from this point on, domain events are recorded until the
    // transaction is committed.
    const transaction = serviceAPI.startTransaction((error) => {
        // custom rollback logic
    );

    try {
        // let the entity handle the domain logic
        serviceAPI.dispatch(conversation.addMessage(sender, messageContent));
        
        // dispatch domain events, we have success
        serviceAPI.commitTransaction(transaction);
    } catch (error) {
        // we have failed to fulfil our one and only job
        serviceAPI.rollbackTransaction(transaction, error);

        // may as well own up to it
        serviceAPI.dispatch(serviceAPI.error(error));
    }
  }
);
```