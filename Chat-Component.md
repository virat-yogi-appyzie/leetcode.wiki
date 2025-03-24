# Chat Component Technical Design with Server Actions

## Updated Project Structure
```
/src
├── app/
│   ├── (components)/
│   │   └── chat/
│   │       ├── ChatWindow.tsx
│   │       ├── ChatInput.tsx
│   │       └── ChatMessage.tsx
│   └── actions/
│       └── chat-actions.ts
├── lib/
│   ├── prisma/
│   │   ├── schema.prisma
│   │   └── client.ts
│   └── utils/
│       └── tokenManager.ts
└── types/
    └── chat.ts
```

## Prisma Schema (Unchanged)
```prisma
model Conversation {
  id            String         @id @default(cuid())
  userId        String
  contextType   ContextType
  contextId     String
  messages      Message[]
  totalTokens   Int            @default(0)
  createdAt     DateTime       @default(now())
  updatedAt     DateTime       @updatedAt
}

model Message {
  id             String         @id @default(cuid())
  conversationId String
  conversation   Conversation   @relation(fields: [conversationId], references: [id])
  role           MessageRole
  content        String
  tokens         Int
  createdAt      DateTime       @default(now())
}

enum ContextType {
  LEARNING_ROADMAP
  COURSE_STEP
  USER_SUPPORT
  GENERAL
}

enum MessageRole {
  USER
  AI
  SYSTEM
}
```

## Server Actions Implementation
```typescript
// app/actions/chat-actions.ts
'use server';

import { prisma } from '@/lib/prisma/client';
import { TokenManager } from '@/lib/utils/tokenManager';
import { auth } from '@/lib/auth'; // Your authentication utility
import { OpenAI } from 'openai'; // Or your preferred AI service

export async function sendMessage(
  prevState: {
    conversationId?: string;
    messages: Array<{role: string, content: string}>
  },
  formData: FormData
) {
  // Authenticate user
  const { user } = await auth();
  if (!user) {
    throw new Error('User not authenticated');
  }

  const message = formData.get('message') as string;
  const contextType = formData.get('contextType') as ContextType;
  const contextId = formData.get('contextId') as string;

  // Retrieve or create conversation
  let conversation = prevState.conversationId 
    ? await prisma.conversation.findUnique({
        where: { id: prevState.conversationId },
        include: { messages: true }
      })
    : null;

  if (!conversation) {
    conversation = await prisma.conversation.create({
      data: {
        userId: user.id,
        contextType,
        contextId
      }
    });
  }

  // Check token limits and potentially summarize
  if (!TokenManager.canAddMessage(conversation, message)) {
    const summary = TokenManager.maybeSummarizeConversation(conversation);
    if (summary) {
      // Handle conversation summarization logic
    }
  }

  // Save user message
  const userMessage = await prisma.message.create({
    data: {
      conversationId: conversation.id,
      role: 'USER',
      content: message,
      tokens: TokenManager.countTokens(message)
    }
  });

  // Generate AI response (simplified example)
  const openai = new OpenAI();
  const aiResponse = await openai.chat.completions.create({
    model: "gpt-3.5-turbo",
    messages: [
      ...conversation.messages.map(m => ({
        role: m.role.toLowerCase(),
        content: m.content
      })),
      { role: "user", content: message }
    ]
  });

  const responseText = aiResponse.choices[0].message.content || '';

  // Save AI message
  const aiMessage = await prisma.message.create({
    data: {
      conversationId: conversation.id,
      role: 'AI',
      content: responseText,
      tokens: TokenManager.countTokens(responseText)
    }
  });

  // Update conversation token count
  await prisma.conversation.update({
    where: { id: conversation.id },
    data: { 
      totalTokens: {
        increment: userMessage.tokens + aiMessage.tokens 
      }
    }
  });

  // Return updated state
  return {
    conversationId: conversation.id,
    messages: [
      ...prevState.messages,
      { role: 'USER', content: message },
      { role: 'AI', content: responseText }
    ]
  };
}
```

## Client Component
```typescript
// app/(components)/chat/ChatWindow.tsx
'use client';

import { useCallback, useReducer } from 'react';
import { sendMessage } from '@/app/actions/chat-actions';
import ChatInput from './ChatInput';
import ChatMessage from './ChatMessage';

interface ChatWindowProps {
  contextType: ContextType;
  contextId: string;
}

export default function ChatWindow({ 
  contextType, 
  contextId 
}: ChatWindowProps) {
  const [state, dispatch] = useReducer(
    (state, action) => {
      switch (action.type) {
        case 'UPDATE_MESSAGES':
          return { ...state, messages: action.payload };
        default:
          return state;
      }
    },
    { 
      conversationId: null, 
      messages: [] 
    }
  );

  const handleSubmit = useCallback(async (formData: FormData) => {
    formData.append('contextType', contextType);
    formData.append('contextId', contextId);

    try {
      const newState = await sendMessage(state, formData);
      dispatch({ 
        type: 'UPDATE_MESSAGES', 
        payload: newState.messages 
      });
    } catch (error) {
      console.error('Message send error:', error);
      // Handle error state
    }
  }, [contextType, contextId, state]);

  return (
    <div className="chat-window">
      <div className="messages">
        {state.messages.map((msg, index) => (
          <ChatMessage 
            key={index} 
            role={msg.role} 
            content={msg.content} 
          />
        ))}
      </div>
      <form action={handleSubmit}>
        <ChatInput />
      </form>
    </div>
  );
}
```

## ChatInput Component
```typescript
// app/(components)/chat/ChatInput.tsx
'use client';

export default function ChatInput() {
  return (
    <div className="chat-input">
      <input
        type="text"
        name="message"
        placeholder="Type your message..."
        required
      />
      <button type="submit">Send</button>
    </div>
  );
}
```

## Key Differences from API Approach
1. Uses Next.js Server Actions instead of API routes
2. Simplified authentication integration
3. Direct use of server-side logic in actions
4. Improved type safety and reduced boilerplate

## Implementation Considerations
- Implement proper error handling
- Add loading states
- Create reusable chat context
- Implement pagination for message history

Would you like me to elaborate on any specific aspect of the server actions implementation or discuss how to integrate this chat component across different parts of your application?

The design provides a flexible, efficient approach to building a chat component using Next.js 13+ Server Actions, focusing on:
- Seamless server-side interaction
- Efficient token management
- Context-aware messaging
- Scalable architecture