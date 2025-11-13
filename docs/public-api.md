## Project API & Component Reference

This document catalogues every exported API route, server action, hook, utility, data helper, and component that the application exposes. Use it as the single source of truth when integrating new features or extending existing behaviour.

- **Audience:** developers adding features or embedding parts of the chat experience
- **Scope:** public exports under `app`, `lib`, `hooks`, `components`, and `artifacts`
- **Notation:** code citations reference the exact lines in the repository; example snippets are illustrative

---

### Authentication & Session Management

**Server Actions**

- **`login(formState, formData)`** — Zod-validates credentials then calls NextAuth `signIn("credentials")`. Returns a `LoginActionState` describing result (`success`, `failed`, etc.). Use in server forms for email/password login.

```18:41:app/(auth)/actions.ts
export const login = async (
  _: LoginActionState,
  formData: FormData
): Promise<LoginActionState> => {
  // ... existing code ...
}
```

- **`register(formState, formData)`** — Creates a new account if the email does not already exist, signs the user in, and returns a `RegisterActionState`.

```54:83:app/(auth)/actions.ts
export const register = async (
  _: RegisterActionState,
  formData: FormData
): Promise<RegisterActionState> => {
  // ... existing code ...
}
```

**NextAuth Adapter**

- `auth`, `signIn`, `signOut`, and REST handlers are exported from `app/(auth)/auth.ts`. Credentials providers support both email/password and guest accounts.

```34:95:app/(auth)/auth.ts
export const {
  handlers: { GET, POST },
  auth,
  signIn,
  signOut,
} = NextAuth({
  // ... existing code ...
});
```

**Guest Sign-in Endpoint**

- `GET /api/auth/guest` triggers the guest credentials provider. Redirects to `/` if already authenticated.

```6:21:app/(auth)/api/auth/guest/route.ts
export async function GET(request: Request) {
  // ... existing code ...
}
```

**Usage Example**

```tsx
// Login server action usage inside a form
"use server";
import { login } from "@/app/(auth)/actions";

export async function loginAction(prevState: LoginActionState, formData: FormData) {
  return login(prevState, formData);
}
```

---

### Chat REST API

| Endpoint | Methods | Description |
| --- | --- | --- |
| `/api/chat` | `POST`, `DELETE` | Send chat messages and start streaming AI responses; delete chats |
| `/api/chat/:id/stream` | `GET` | Resume/continue a suspended stream for chat `id` |
| `/api/history` | `GET`, `DELETE` | Paginated chat history and bulk deletion |
| `/api/document` | `GET`, `POST`, `DELETE` | Manage artifact documents |
| `/api/files/upload` | `POST` | Authenticated uploads to Vercel Blob (≤5 MB JPEG/PNG) |
| `/api/suggestions` | `GET` | Fetch saved document suggestions |
| `/api/vote` | `GET`, `PATCH` | Retrieve and submit message votes |

**POST `/api/chat`**

- Validates payload with `postRequestBodySchema` (`message.parts` accept text or image file descriptors).
- Authenticates session and enforces message quotas based on `entitlementsByUserType`.
- Streams AI responses with tool support (`getWeather`, `createDocument`, `updateDocument`, `requestSuggestions`).
- Persists messages, stream usage, and chat metadata.

```88:311:app/(chat)/api/chat/route.ts
export async function POST(request: Request) {
  // ... existing code ...
}
```

**DELETE `/api/chat?id=<chatId>`**

- Authenticated deletion of a chat and associated messages/votes/streams.

```314:337:app/(chat)/api/chat/route.ts
export async function DELETE(request: Request) {
  // ... existing code ...
}
```

**GET `/api/chat/[id]/stream`**

- Resumes a resumable stream if available, otherwise replays the last assistant message when recent.

```14:113:app/(chat)/api/chat/[id]/stream/route.ts
export async function GET(
  _: Request,
  { params }: { params: Promise<{ id: string }> }
) {
  // ... existing code ...
}
```

**Other Routes**

- `/api/document`: Fetch, persist, and prune artifact document versions. Enforces document ownership.
- `/api/history`: Cursor-based pagination via `starting_after` / `ending_before`.
- `/api/suggestions`: Returns AI-generated suggestions saved for a document (owner-only).
- `/api/vote`: Returns votes for a chat and allows patching `up`/`down` votes.
- `/api/files/upload`: Accepts multipart form with `file`, validates, uploads via `put`.

**Example Request**

```ts
const response = await fetch("/api/chat", {
  method: "POST",
  body: JSON.stringify({
    id: crypto.randomUUID(),
    message: {
      id: crypto.randomUUID(),
      role: "user",
      parts: [{ type: "text", text: "Explain resumable streams." }],
    },
    selectedChatModel: "chat-model",
    selectedVisibilityType: "private",
  }),
});
```

---

### Server Actions (Chat)

- `saveChatModelAsCookie(model)` — persists model choice into `chat-model` cookie.
- `generateTitleFromUserMessage({ message })` — streams AI text to produce human-readable chat title.
- `deleteTrailingMessages({ id })` — deletes messages newer than the target message.
- `updateChatVisibility({ chatId, visibility })` — updates chat visibility in DB.

```15:51:app/(chat)/actions.ts
export async function saveChatModelAsCookie(model: string) { /* ... */ }
export async function generateTitleFromUserMessage({ message }: { message: UIMessage }) {
  // ... existing code ...
}
```

Usage example:

```ts
import { saveChatModelAsCookie } from "@/app/(chat)/actions";

await saveChatModelAsCookie("chat-model-reasoning");
```

---

### AI Providers, Models & Prompts

- **`myProvider`** selects mock models in tests or Vercel AI Gateway models in production, including reasoning middleware for the reasoning model.

```9:36:lib/ai/providers.ts
export const myProvider = isTestEnvironment ? /* mock provider */ : customProvider({ /* ... */ });
```

- **Prompts** (`artifactsPrompt`, `systemPrompt`, `codePrompt`, `sheetPrompt`, `updateDocumentPrompt`, `titlePrompt`) define system behaviour for various tools.

```35:121:lib/ai/prompts.ts
export const systemPrompt = ({ selectedChatModel, requestHints }) => { /* ... */ };
```

- **Entitlements** define quotas per `UserType`.
- **Models** expose `chatModels` array and `DEFAULT_CHAT_MODEL` for UI selection.

**Usage Example**

```ts
import { myProvider } from "@/lib/ai/providers";

const result = await myProvider
  .languageModel("chat-model")
  .generateText({ prompt: "Hello there" });
```

---

### AI Tools (Artifacts & Suggestions)

- **`createDocument({ session, dataStream })`** — Streams artifact creation. Writes metadata (`data-kind`, `data-title`, etc.) to the UI stream and persists document via handlers.
- **`updateDocument({ session, dataStream })`** — Fetches latest document, streams updated content, persists changes.
- **`getWeather`** — Accepts coordinates or city, optionally geocodes, returns Open-Meteo data or error message.
- **`requestSuggestions({ session, dataStream })`** — Streams up to five suggestions for a document and persists them.

```16:76:lib/ai/tools/create-document.ts
export const createDocument = ({ session, dataStream }: CreateDocumentProps) =>
  tool({
    // ... existing code ...
  });
```

**Usage Example: registering tools**

```ts
import { createDocument, updateDocument } from "@/lib/ai/tools/create-document";

const tools = {
  createDocument: createDocument({ session, dataStream }),
  updateDocument: updateDocument({ session, dataStream }),
};
```

---

### Artifact Pipeline

- **`createDocumentHandler(config)`** — Factory that wraps artifact handlers to persist documents.
- **`documentHandlersByArtifactKind`** — Registered handlers for `"text"`, `"code"`, `"sheet"`.
- **`artifactKinds`** — Literal tuple of supported artifact types.

```39:98:lib/artifacts/server.ts
export function createDocumentHandler<T extends ArtifactKind>(config: { /* ... */ }): DocumentHandler<T> {
  // ... existing code ...
}
```

**Handlers**

- `textDocumentHandler` — Streams markdown text via `streamText` with smooth chunking.
- `codeDocumentHandler` — Streams `code` object via `streamObject`.
- `sheetDocumentHandler` — Streams CSV content and writes to `data-sheetDelta`.

```7:73:artifacts/code/server.ts
export const codeDocumentHandler = createDocumentHandler<"code">({
  // ... existing code ...
});
```

---

### Database Query Layer (`lib/db/queries.ts`)

All functions throw `ChatSDKError` with surface `database` on failure.

- **Users:** `getUser(email)`, `createUser(email, password)`, `createGuestUser()`
- **Chats:** `saveChat`, `deleteChatById`, `deleteAllChatsByUserId`, `getChatsByUserId`, `getChatById`, `updateChatVisibilityById`, `updateChatLastContextById`
- **Messages:** `saveMessages`, `getMessagesByChatId`, `getMessageById`, `deleteMessagesByChatIdAfterTimestamp`, `getMessageCountByUserId`
- **Streams:** `createStreamId`, `getStreamIdsByChatId`
- **Documents:** `saveDocument`, `getDocumentsById`, `getDocumentById`, `deleteDocumentsByIdAfterTimestamp`
- **Suggestions:** `saveSuggestions`, `getSuggestionsByDocumentId`
- **Votes:** `voteMessage`, `getVotesByChatId`

```45:593:lib/db/queries.ts
export async function getUser(email: string): Promise<User[]> { /* ... */ }
// ... existing code ...
export async function getStreamIdsByChatId({ chatId }: { chatId: string }) { /* ... */ }
```

**Usage Example**

```ts
import { getChatsByUserId } from "@/lib/db/queries";

const { chats, hasMore } = await getChatsByUserId({
  id: session.user.id,
  limit: 20,
  startingAfter: null,
  endingBefore: null,
});
```

---

### Utilities & Types (`lib`)

- **`cn(...inputs)`** — Tailwind class merge helper.
- **`fetcher(url)`** — Wrapper that throws `ChatSDKError` when response is not OK.
- **`fetchWithErrorHandlers`** — Fetch with offline detection and `ChatSDKError` conversion.
- **`getLocalStorage(key)`**, **`generateUUID()`**, **`getMostRecentUserMessage`**, **`getTrailingMessageId`**, **`sanitizeText`**, **`convertToUIMessages`**, **`getTextFromMessage`** provide helpers for chat UX.

```14:116:lib/utils.ts
export function cn(...inputs: ClassValue[]) { return twMerge(clsx(inputs)); }
export const fetcher = async (url: string) => { /* ... */ }
```

- **Types:** `ChatTools`, `CustomUIDataTypes`, `ChatMessage`, `Attachment`, `messageMetadataSchema` centralize typing between server and client.

```11:59:lib/types.ts
export type ChatTools = { /* ... */ };
export type ChatMessage = UIMessage<MessageMetadata, CustomUIDataTypes, ChatTools>;
```

- **Errors:** `ChatSDKError`, `visibilityBySurface`, `getMessageByErrorCode`.

```38:137:lib/errors.ts
export class ChatSDKError extends Error { /* ... */ }
```

- **Usage Metrics:** `AppUsage` type and helpers in `lib/usage.ts` (consult file for quota tracking details).

---

### React Hooks (`hooks/`)

| Hook | Purpose | Notes |
| --- | --- | --- |
| `useArtifact()` / `useArtifactSelector(selector)` | SWR-backed state container for the currently open artifact | Maintains content, title, metadata |
| `useAutoResume({ autoResume, initialMessages, resumeStream, setMessages })` | Automatically resumes streaming when last message came from user; applies appended message from data stream | Useful in page hydration |
| `useChatVisibility({ chatId, initialVisibilityType })` | Synchronizes visibility changes with SWR cache and server action | Calls `updateChatVisibility` internally |
| `useMessages({ status })` | Manages scroll refs, view state, and `hasSentMessage` flag | Used by `Messages` component |
| `useIsMobile()` | Media-query hook based on `768px` breakpoint | Returns boolean |
| `useScrollToBottom()` | Scroll behavior controller with observers and SWR-backed scroll flags | Provides `containerRef`, `scrollToBottom`, viewport callbacks |

```24:88:hooks/use-artifact.ts
export function useArtifactSelector<Selected>(selector: Selector<Selected>) { /* ... */ }
// ... existing code ...
export function useArtifact() { /* ... */ }
```

**Usage Example**

```tsx
import { useArtifact } from "@/hooks/use-artifact";

export function ArtifactTitle() {
  const { artifact } = useArtifact();
  return <h2>{artifact.title}</h2>;
}
```

---

### Core Components (`components/`)

> All components are client components unless otherwise noted; import from their file paths for tree-shaking.

**Chat Surface**

- `Chat` — High-level orchestrator that wires `useChat`, handles attachments, usage telemetry, auto-resume, and renders child modules (`ChatHeader`, `Messages`, `MultimodalInput`, `Artifact`).
- `ChatHeader` — Renders chat title area, model switcher, visibility selector, and controls.
- `Messages` / `Message` / `message-*` — Render conversation stream, support voting, citations, reasoning, attachments.
- `MultimodalInput` — Text input with model selector, visibility controls, attachments handling, streaming state.
- `Artifact` — Right-side artifact pane with versioning, diff view, toolbar, and inline editing.

```36:529:components/artifact.tsx
export const Artifact = memo(PureArtifact, (prevProps, nextProps) => {
  // ... existing code ...
});
```

**Sidebar & Navigation**

- `AppSidebar` — Layout shell combining toggle buttons, chat history, and user nav; handles "delete all" confirmation.
- `SidebarHistory` & `SidebarHistoryItem` — Paginated history list using SWR infinite pagination.
- `SidebarToggle`, `SidebarUserNav` — Controls for mobile/desktop toggles and user menu.

```34:140:components/app-sidebar.tsx
export function AppSidebar({ user }: { user: User | undefined }) { /* ... */ }
```

**Artifacts UI**

- `artifact-actions`, `artifact-close-button`, `artifact-messages`, `document-preview`, `diffview`, `toolbar`, `version-footer` — Compose the artifact editing experience, including version navigation and toolbars.
- `create-artifact` — Trigger component for artifact creation.

**Elements Library (`components/elements/`)**

Reusable building blocks for AI responses (context banners, tool call renderers, reasoning traces, inline citations, etc.). Each file exports a component matching its filename, e.g. `CodeBlock`, `Conversation`, `Tool`, `Task`, `Suggestion`, etc.

**Data Streaming**

- `DataStreamProvider` / `DataStreamHandler` — Context provider and effect hook that listen to SSE data parts and update artifact state.

**Forms & Auth**

- `AuthForm` — Login/register form using server actions and server/client error states.
- `SubmitButton`, `SignOutForm` — Controlled form buttons aligning with server actions.

**Miscellaneous**

- `Console` — Debug console for streaming data parts.
- `Greeting`, `Weather`, `ModelSelector`, `SuggestedActions`, `Suggestion`.
- `Toast`, `MessageActions`, `MessageEditor`, `MessageReasoning` — Compose message-level UX.

**Usage Example**

```tsx
import { Chat } from "@/components/chat";

export default function ChatPage({ params }) {
  return (
    <Chat
      id={params.id}
      initialMessages={[]}
      initialChatModel="chat-model"
      initialVisibilityType="private"
      isReadonly={false}
      autoResume
    />
  );
}
```

---

### UI Primitives (`components/ui/`)

ShadCN-inspired primitive components (Button, Card, Input, Select, Sidebar, Tooltip, etc.). Each file exports one or more components aligned with Radix UI patterns. They are intended as the design system layer.

```1:40:components/ui/button.tsx
const buttonVariants = cva(/* ... */);
export const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(/* ... */);
```

Use them consistently to maintain styling and accessibility:

```tsx
import { Button } from "@/components/ui/button";

<Button variant="outline" type="button">Retry</Button>;
```

---

### Artifact Client Renderers (`artifacts/*/client.tsx`)

- `textArtifact`, `codeArtifact`, `sheetArtifact`, `imageArtifact` supply client-side renderers for artifact content. Each exposes `{ kind, label, icon, content, initialize? }`.

```1:120:artifacts/text/client.tsx
export const textArtifact = {
  kind: "text",
  label: "Document",
  // ... existing code ...
};
```

Integrate via `artifactDefinitions` in `components/artifact.tsx`.

---

### Suggestion APIs (`artifacts/actions.ts`)

- `getSuggestions({ documentId })` — Server action wrapper over DB query, returns `Suggestion[]`.

```5:8:artifacts/actions.ts
export async function getSuggestions({ documentId }: { documentId: string }) {
  // ... existing code ...
}
```

Usage:

```ts
import { getSuggestions } from "@/artifacts/actions";

const suggestions = await getSuggestions({ documentId });
```

---

### Visibility & Voting Components

- `VisibilitySelector` — Dropdown for `public`/`private` states; couples with `useChatVisibility`.
- `MessageActions` — Includes `Vote` controls backed by `/api/vote`.

Ensure to call `useChatVisibility` when embedding `VisibilitySelector` so updates propagate to SWR and server.

---

### Error Handling Strategy

- `ChatSDKError` centralizes HTTP response creation with visibility rules (`visibilityBySurface`). Use `throw new ChatSDKError("unauthorized:chat")` in server modules for consistent messaging.
- `fetcher`/`fetchWithErrorHandlers` consume these JSON payloads and throw `ChatSDKError` on the client.

---

### Implementation Notes & Best Practices

- Prefer SWR for client-side state that mirrors server data (`artifact`, chat history, scroll behaviour).
- Register new artifact handlers via `createDocumentHandler` and append to `documentHandlersByArtifactKind`.
- Extend AI toolset by exporting new `tool(...)` definitions and wiring them into `/api/chat`'s `tools` map.
- Respect quotas by updating `entitlementsByUserType`.
- For new REST endpoints, reuse `ChatSDKError` responses for uniform error payloads.

---

### Change Log / Maintenance

- Update this file whenever adding or modifying exports to avoid drift.
- Document new component props, expected contexts, and required providers.
- Include usage snippets showing integration within Next.js server/client components.
