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

    // let the entity handle the domain logic
    serviceAPI.dispatch(conversation.add(sender, message));
  }
);
```