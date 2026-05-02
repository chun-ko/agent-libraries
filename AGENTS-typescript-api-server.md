



## Best Practice

- Avoid unnecessary null and undefined check: especially for private or non export function, where the caller knows in advance
- Always has an test when logic is changed. If playwright is already setup, integration test would be preferable. If test does not exist in the first place, before any code change, build an integration test to capture the current behavior, then update or create new test to capture what has been changed.

## Github Workflow

- All Github Action should use the commit sha instead of version, such as v1, v2. This reduces the supply chain attack
- Make sure any action are Node 24 or above


## Code Standard
- Strict Typing: No `any.` Use interfaces for all data structures.
- Config First: Every new environment variable must be added to the Zod schema in src/config/config.ts. The app must not start if validation fails.
- The Service Pattern: Do not put Web3 logic or DB queries inside Hono route handlers. Create a `Service` class and inject it.
- Functional Error Handling: Prefer returning `Result` types or using structured `try/catch` that maps to specific HTTP exceptions.
- Web3 Safety: Always validate Ethereum addresses using `ethers.isAddress()` or a Zod regex before attempting contract calls.
- Naming Conventions:
    * Classes: PascalCase (e.g., AccountService)
    * Functions/Variables: camelCase
    * Files: `kebab-case` (e.g., web3-provider.ts)


### Folder & File Rules

- Encapsulation: Keep logic related to a specific domain (e.g., "Yield Farming") inside its own module folder.
- Controller/Service Separation:
    * *.controller.ts: Only handles Hono request/response and input validation.
    * *.service.ts: Contains the "Spring-style" business logic and cross-service orchestration.
    * *.repository.ts or *.contract.ts: Handles the raw data fetching (SQL or JSON-RPC).
- Barrel Exports: Use index.ts files within module folders to export only what is necessary to the rest of the application.
- Dependency Direction: Modules can depend on common/ and infrastructure/, but should avoid deep circular dependencies between each other.


## Folder Structure for Backend, API Server

This approach groups code by "what it does" rather than "what type of file it is." This makes it easier for an AI agent to locate all related logic for a specific feature.

```
src/
├── config/                 # Global configuration & Zod schemas
├── common/                 # Shared utilities, middlewares, and base classes
│   ├── middleware/         # Hono middlewares (auth, logging)
│   └── utils/              # Web3 formatting, math, etc.
├── modules/                # Feature-based domains
│   ├── wallet/             # Wallet Domain
│   │   ├── wallet.controller.ts
│   │   ├── wallet.service.ts
│   │   ├── wallet.schema.ts    # Zod input validation
│   │   └── wallet.repository.ts
│   ├── staking/            # Staking Domain
│   │   ├── staking.service.ts
│   │   ├── staking.contract.ts # Contract interaction logic
│   │   └── staking.controller.ts
│   └── tokens/             # Token Domain
├── infrastructure/         # External systems
│   ├── database/           # Prisma/Drizzle setup
│   └── blockchain/         # Provider setup (Ethers/Viem instances)
└── index.ts                # Application entry point & route registration
```

Example of a Module Entry Point (modules/wallet/index.ts):

```typescript
import { Hono } from 'hono';
import { WalletController } from './wallet.controller';
import { WalletService } from './wallet.service';

const walletService = new WalletService();
const walletController = new WalletController(walletService);

const walletRouter = new Hono();

walletRouter.get('/:address', (c) => walletController.getBalance(c));

export { walletRouter };
```

By instructing the agent to follow this Module-first approach, you prevent the code from turning into "spaghetti" as you add more Web3 integrations and Hono routes.
