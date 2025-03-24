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

```typescript
// components/chat/ChatMessage.tsx
'use client';

import React from 'react';
import { cn } from '@/lib/utils'; // Tailwind class merger utility
import { 
  User2Icon, 
  BotIcon, 
  CopyIcon, 
  ThumbsUpIcon, 
  ThumbsDownIcon 
} from 'lucide-react';

// Define message types for type safety
export type MessageRole = 'USER' | 'AI' | 'SYSTEM';

// Interface for message props
interface ChatMessageProps {
  role: MessageRole;
  content: string;
  timestamp?: Date;
  onFeedback?: (type: 'LIKE' | 'DISLIKE') => void;
}

export default function ChatMessage({ 
  role, 
  content, 
  timestamp = new Date(),
  onFeedback 
}: ChatMessageProps) {
  // Copy message to clipboard
  const handleCopyMessage = () => {
    navigator.clipboard.writeText(content)
      .then(() => {
        // Optional: Show tooltip or toast
        console.log('Message copied to clipboard');
      })
      .catch(err => {
        console.error('Failed to copy message', err);
      });
  };

  // Render icon based on message role
  const renderIcon = () => {
    switch (role) {
      case 'USER':
        return <User2Icon className="w-5 h-5 text-blue-500" />;
      case 'AI':
        return <BotIcon className="w-5 h-5 text-green-500" />;
      case 'SYSTEM':
        return <InfoIcon className="w-5 h-5 text-gray-500" />;
    }
  };

  // Determine message container classes
  const messageClasses = cn(
    "flex gap-3 p-4 rounded-lg mb-4 max-w-full",
    {
      "bg-blue-50 self-end": role === 'USER',
      "bg-green-50 self-start": role === 'AI',
      "bg-gray-100 text-gray-700": role === 'SYSTEM'
    }
  );

  return (
    <div className={`flex items-start ${role === 'USER' ? 'justify-end' : 'justify-start'}`}>
      <div className={messageClasses}>
        {/* Message Icon */}
        <div className="flex-shrink-0">
          {renderIcon()}
        </div>

        {/* Message Content */}
        <div className="flex-grow">
          <div className="text-sm">
            {content}
          </div>

          {/* Optional Timestamp */}
          <div className="text-xs text-gray-500 mt-1">
            {timestamp.toLocaleTimeString()}
          </div>
        </div>

        {/* Message Actions */}
        <div className="flex flex-col gap-2">
          {/* Copy Message */}
          <button 
            onClick={handleCopyMessage}
            className="hover:bg-gray-200 p-1 rounded"
            title="Copy Message"
          >
            <CopyIcon className="w-4 h-4 text-gray-600" />
          </button>

          {/* Feedback Buttons (for AI messages) */}
          {role === 'AI' && onFeedback && (
            <div className="flex flex-col gap-1">
              <button 
                onClick={() => onFeedback('LIKE')}
                className="hover:bg-green-100 p-1 rounded"
                title="Helpful Response"
              >
                <ThumbsUpIcon className="w-4 h-4 text-green-600" />
              </button>
              <button 
                onClick={() => onFeedback('DISLIKE')}
                className="hover:bg-red-100 p-1 rounded"
                title="Unhelpful Response"
              >
                <ThumbsDownIcon className="w-4 h-4 text-red-600" />
              </button>
            </div>
          )}
        </div>
      </div>
    </div>
  );
}

// Helper component for system or info messages
function InfoIcon(props: React.SVGProps<SVGSVGElement>) {
  return (
    <svg 
      xmlns="http://www.w3.org/2000/svg" 
      viewBox="0 0 24 24" 
      fill="none" 
      stroke="currentColor"
      {...props}
    >
      <circle cx="12" cy="12" r="10" />
      <line x1="12" y1="16" x2="12" y2="12" />
      <line x1="12" y1="8" x2="12.01" y2="8" />
    </svg>
  );
}
```

## Key Features
1. Role-based Styling
   - Distinct styles for USER, AI, and SYSTEM messages
   - Dynamic icon rendering
   - Responsive layout

2. Message Actions
   - Copy to clipboard functionality
   - Feedback mechanism for AI responses
   - Timestamp display

3. Accessibility and UX
   - Hover states
   - Tooltips for actions
   - Flexible design

## Usage Example
```typescript
// In your ChatWindow or parent component
<ChatMessage 
  role="USER" 
  content="What is React?" 
  timestamp={new Date()}
  onFeedback={(type) => {
    // Handle feedback (optional)
    console.log(`Feedback: ${type}`);
  }}
/>
```

## Recommended Enhancements
- Add markdown support for code blocks
- Implement more advanced feedback tracking
- Create animations for message entrance
- Add loading states for AI messages

Would you like me to elaborate on any specific aspect of the ChatMessage component or discuss potential additional features?

The implementation provides a flexible, feature-rich component for rendering chat messages with a focus on user experience and extensibility.

# Conversation Summarization Logic

## Comprehensive Summarization Utility
```typescript
// lib/utils/conversationSummarizer.ts
import { OpenAI } from 'openai';
import { prisma } from '@/lib/prisma/client';
import { TokenManager } from './tokenManager';

export interface ConversationSummary {
  id: string;
  summary: string;
  keyPoints: string[];
  totalTokens: number;
  summarizedAt: Date;
}

export class ConversationSummarizer {
  private static openai = new OpenAI();

  /**
   * Generate a comprehensive summary of the conversation
   * @param conversation The full conversation to summarize
   * @returns Summarized conversation details
   */
  static async summarizeConversation(conversation: Conversation): Promise<ConversationSummary> {
    // Retrieve recent messages (last 10 or last 2000 tokens)
    const messages = await this.getRelevantMessages(conversation.id);
    
    // Prepare messages for summarization
    const messagesToSummarize = messages.map(m => `${m.role}: ${m.content}`).join('\n');

    // Generate summary using AI
    const summaryResponse = await this.generateAISummary(messagesToSummarize);

    // Extract key points
    const keyPoints = await this.extractKeyPoints(summaryResponse);

    // Create summary record
    const summarySaved = await prisma.conversationSummary.create({
      data: {
        conversationId: conversation.id,
        summary: summaryResponse,
        keyPoints: keyPoints,
        totalTokens: TokenManager.countTokens(summaryResponse)
      }
    });

    // Archive or truncate original messages
    await this.archiveOriginalMessages(conversation.id, messages);

    return {
      id: summarySaved.id,
      summary: summaryResponse,
      keyPoints,
      totalTokens: summarySaved.totalTokens,
      summarizedAt: new Date()
    };
  }

  /**
   * Retrieve most relevant messages for summarization
   * @param conversationId Conversation to retrieve messages from
   * @returns Array of recent messages
   */
  private static async getRelevantMessages(conversationId: string) {
    // Retrieve last 10 messages or messages within token limit
    const messages = await prisma.message.findMany({
      where: { conversationId },
      orderBy: { createdAt: 'desc' },
      take: 10
    });

    // Filter to stay within token limit
    let totalTokens = 0;
    return messages.filter(message => {
      const messageTokens = TokenManager.countTokens(message.content);
      if (totalTokens + messageTokens <= 2000) {
        totalTokens += messageTokens;
        return true;
      }
      return false;
    }).reverse(); // Restore chronological order
  }

  /**
   * Generate AI-powered summary
   * @param conversationText Text to summarize
   * @returns Generated summary
   */
  private static async generateAISummary(conversationText: string): Promise<string> {
    const response = await this.openai.chat.completions.create({
      model: 'gpt-3.5-turbo',
      messages: [
        {
          role: 'system',
          content: `You are an expert summarizer. Provide a concise, objective summary of the conversation. 
          Focus on:
          - Main topics discussed
          - Key insights or decisions
          - Unresolved questions
          - Context of the conversation
          
          Maintain a neutral, professional tone.`
        },
        {
          role: 'user',
          content: `Please summarize the following conversation:\n\n${conversationText}`
        }
      ],
      max_tokens: 300,
      temperature: 0.3
    });

    return response.choices[0].message.content || 'No summary generated.';
  }

  /**
   * Extract key points from the summary
   * @param summary Generated summary
   * @returns Array of key points
   */
  private static async extractKeyPoints(summary: string): Promise<string[]> {
    const response = await this.openai.chat.completions.create({
      model: 'gpt-3.5-turbo',
      messages: [
        {
          role: 'system',
          content: 'Extract 3-5 distinct, concise key points from the given summary.'
        },
        {
          role: 'user',
          content: summary
        }
      ],
      max_tokens: 100,
      temperature: 0.2
    });

    const keyPointsText = response.choices[0].message.content || '';
    return keyPointsText
      .split('\n')
      .map(point => point.replace(/^\d+\.\s*/, '').trim())
      .filter(point => point.length > 0);
  }

  /**
   * Archive or truncate original messages after summarization
   * @param conversationId Conversation to process
   * @param messages Messages to archive
   */
  private static async archiveOriginalMessages(
    conversationId: string, 
    messages: Message[]
  ) {
    // Option 1: Soft delete messages
    await prisma.message.updateMany({
      where: { 
        id: { in: messages.map(m => m.id) } 
      },
      data: { 
        isArchived: true 
      }
    });

    // Option 2: Delete original messages (uncomment if preferred)
    // await prisma.message.deleteMany({
    //   where: { 
    //     id: { in: messages.map(m => m.id) } 
    //   }
    // });
  }

  /**
   * Retrieve previous summaries for a conversation
   * @param conversationId Conversation to retrieve summaries for
   * @returns Array of previous summaries
   */
  static async getPreviousSummaries(conversationId: string) {
    return prisma.conversationSummary.findMany({
      where: { conversationId },
      orderBy: { createdAt: 'desc' },
      take: 3
    });
  }
}

// Update Prisma Schema
// Add to your existing schema
model ConversationSummary {
  id             String   @id @default(cuid())
  conversationId String
  summary        String
  keyPoints      String[]
  totalTokens    Int
  createdAt      DateTime @default(now())
}
```

## Integration in Token Manager
```typescript
// lib/utils/tokenManager.ts
export class TokenManager {
  // Existing methods...

  static maybeSummarizeConversation(conversation: Conversation): Promise<ConversationSummary | null> {
    // Determine if summarization is needed
    const shouldSummarize = 
      conversation.totalTokens > this.MAX_CONVERSATION_TOKENS * 0.9;

    if (shouldSummarize) {
      return ConversationSummarizer.summarizeConversation(conversation);
    }

    return Promise.resolve(null);
  }
}
```

## Key Features of Summarization
1. Intelligent Message Selection
   - Retrieves most recent and relevant messages
   - Respects token limits
   - Maintains conversation context

2. AI-Powered Summarization
   - Generates concise, objective summaries
   - Extracts key points
   - Maintains professional tone

3. Flexible Archiving
   - Option to soft delete or archive messages
   - Preserves conversation history
   - Manages token usage

4. Additional Metadata
   - Stores summaries with key points
   - Tracks total tokens
   - Timestamps summaries

## Recommended Enhancements
- Implement caching for summaries
- Add more sophisticated context preservation
- Create fallback summarization for edge cases
- Develop multi-lingual support

Would you like me to elaborate on any specific aspect of the summarization strategy? I can provide more details on the AI prompting, archiving mechanism, or integration approaches.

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