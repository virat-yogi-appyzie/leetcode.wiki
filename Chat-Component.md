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

# Chat Component Integration Guide

## Integration Patterns

### 1. Context-Specific Chat Integration

#### Learning Roadmap Context
```typescript
// app/(learning)/roadmap/[roadmapId]/page.tsx
import ChatWindow from '@/components/chat/ChatWindow';

export default function RoadmapDetailPage({ params }) {
  const { roadmapId } = params;

  return (
    <div className="roadmap-detail-container">
      <RoadmapContent roadmapId={roadmapId} />
      <ChatWindow 
        contextType="LEARNING_ROADMAP" 
        contextId={roadmapId}
        initialContext={{
          roadmapTitle: "Web Development Mastery",
          currentStep: "React Fundamentals"
        }}
      />
    </div>
  );
}
```

#### Course Step Context
```typescript
// app/(learning)/course/[courseId]/[stepId]/page.tsx
import ChatWindow from '@/components/chat/ChatWindow';

export default function CourseStepPage({ params }) {
  const { courseId, stepId } = params;

  return (
    <div className="course-step-container">
      <StepContent courseId={courseId} stepId={stepId} />
      <ChatWindow 
        contextType="COURSE_STEP" 
        contextId={stepId}
        initialContext={{
          courseTitle: "Advanced React",
          stepTitle: "State Management Techniques"
        }}
      />
    </div>
  );
}
```

### 2. Floating Chat Component
```typescript
// components/layout/FloatingChatButton.tsx
'use client';

import { useState } from 'react';
import ChatWindow from '@/components/chat/ChatWindow';

export default function FloatingChatButton() {
  const [isChatOpen, setIsChatOpen] = useState(false);

  return (
    <div className="fixed bottom-4 right-4 z-50">
      {isChatOpen ? (
        <div className="w-96 h-[500px] shadow-lg rounded-lg">
          <ChatWindow 
            contextType="USER_SUPPORT" 
            contextId="global-support"
            onClose={() => setIsChatOpen(false)}
          />
        </div>
      ) : (
        <button 
          onClick={() => setIsChatOpen(true)}
          className="bg-blue-500 text-white p-4 rounded-full shadow-lg"
        >
          Support Chat
        </button>
      )}
    </div>
  );
}
```

### 3. Modal-Based Chat Integration
```typescript
// components/ui/ChatModal.tsx
'use client';

import { Dialog } from '@/components/ui/dialog';
import ChatWindow from '@/components/chat/ChatWindow';

interface ChatModalProps {
  isOpen: boolean;
  onClose: () => void;
  contextType: ContextType;
  contextId: string;
}

export function ChatModal({ 
  isOpen, 
  onClose, 
  contextType, 
  contextId 
}: ChatModalProps) {
  return (
    <Dialog open={isOpen} onOpenChange={onClose}>
      <DialogContent className="max-w-2xl">
        <DialogHeader>
          <DialogTitle>Get Help</DialogTitle>
        </DialogHeader>
        <ChatWindow 
          contextType={contextType}
          contextId={contextId}
        />
      </DialogContent>
    </Dialog>
  );
}
```

### 4. Inline Context-Aware Assistant
```typescript
// components/learning/StepAssistant.tsx
'use client';

import { useState } from 'react';
import ChatWindow from '@/components/chat/ChatWindow';

interface StepAssistantProps {
  stepId: string;
  topic: string;
}

export default function StepAssistant({ 
  stepId, 
  topic 
}: StepAssistantProps) {
  const [isAssistantVisible, setIsAssistantVisible] = useState(false);

  return (
    <div className="step-assistant">
      <button 
        onClick={() => setIsAssistantVisible(!isAssistantVisible)}
        className="bg-green-500 text-white p-2 rounded"
      >
        {isAssistantVisible ? 'Hide Assistant' : `Get Help with ${topic}`}
      </button>
      
      {isAssistantVisible && (
        <div className="mt-4">
          <ChatWindow 
            contextType="COURSE_STEP" 
            contextId={stepId}
            initialContext={{
              topic,
              assistantMode: 'learning-helper'
            }}
          />
        </div>
      )}
    </div>
  );
}
```

## Advanced Integration Techniques

### Context Enrichment
```typescript
// Enhance chat context with additional metadata
const enrichedContext = {
  contextType: 'COURSE_STEP',
  contextId: stepId,
  metadata: {
    userSkillLevel: 'intermediate',
    learningGoals: ['Understand React Hooks'],
    previousInteractions: getPreviousInteractions(stepId),
    recommendedResources: getRelevantResources(stepId)
  }
};
```

### Persistent Chat State Management
```typescript
// lib/hooks/useChatState.ts
import { useState, useEffect } from 'react';
import { getConversationHistory } from '@/lib/services/chatService';

export function useChatState(contextType, contextId) {
  const [messages, setMessages] = useState([]);
  const [conversationId, setConversationId] = useState(null);

  useEffect(() => {
    // Load previous conversation
    async function loadConversation() {
      const history = await getConversationHistory(
        contextType, 
        contextId
      );
      setMessages(history.messages);
      setConversationId(history.id);
    }
    
    loadConversation();
  }, [contextType, contextId]);

  return { messages, conversationId, setMessages };
}
```

## Best Practices
1. Always provide a clear context type
2. Use unique context IDs
3. Implement proper error handling
4. Add loading and error states
5. Respect user privacy
6. Optimize performance with lazy loading

## Recommended Enhancements
- Implement conversation summarization
- Add context-aware resource recommendations
- Create analytics for interaction patterns
- Develop intelligent routing for complex queries
```

## Key Integration Strategies
1. Flexible Context Management
2. Modular Component Design
3. Adaptive User Experience
4. Performance-Oriented Approach

Would you like me to dive deeper into any specific integration pattern or discuss how to implement more advanced features like context-aware recommendations or multi-modal interactions?

The guide provides a comprehensive approach to integrating the chat component across various scenarios, showcasing its flexibility and adaptability to different application contexts.