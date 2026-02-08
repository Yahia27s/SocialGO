# SocialGO
/**
 * GitHub Copilot Prompt
 *
 * Role:
 * You are a senior mobile software architect specialized in
 * React Native, TypeScript, SOLID principles, and scalable architectures.
 *
 * Goal:
 * Design a scalable Social Media Management system intended for
 * an Android mobile application (APK output).
 *
 * Tech Stack:
 * - React Native
 * - TypeScript
 * - Axios for HTTP requests
 * - dotenv for environment variables
 *
 * Architectural Requirements:
 * - Follow SOLID principles strictly
 * - Use Clean Architecture concepts
 * - Apply the Factory Pattern for extensibility
 *
 * Core Requirement:
 * Create a unified interface called ISocialMediaProvider
 * that defines common social media actions.
 *
 * Interface methods:
 * - publishPost(content: string): Promise<void>
 * - getPosts(): Promise<Post[]>
 * - deletePost(postId: string): Promise<void>
 *
 * Initial Platform:
 * - Facebook Graph API
 *
 * Facebook Implementation:
 * - Create a FacebookService class that implements ISocialMediaProvider
 * - Use Axios for API calls
 * - Load credentials from environment variables:
 *   - FACEBOOK_ACCESS_TOKEN
 *   - FACEBOOK_PAGE_ID
 * - Include robust error handling
 * - Add JSDoc comments for all public methods
 *
 * Factory Pattern:
 * - Implement SocialMediaFactory
 * - Factory should return a provider instance based on a string key
 *   Example: SocialMediaFactory.create("facebook")
 * - Factory must be Open/Closed for future platforms
 *
 * Mobile Context Constraints:
 * - Code must be compatible with React Native (Android APK build)
 * - Avoid Node-only APIs unless explicitly abstracted
 * - Environment variables should be compatible with React Native (.env)
 *
 * Suggested Folder Structure:
 *
 * src/
 * ├── core/
 * │   └── interfaces/
 * │       └── ISocialMediaProvider.ts
 * ├── services/
 * │   └── FacebookService.ts
 * ├── factories/
 * │   └── SocialMediaFactory.ts
 * ├── config/
 * │   └── env.ts
 * └── app.ts
 *
 * Code Quality Rules:
 * - No business logic inside UI components
 * - Strong typing, no implicit any
 * - Clear separation of concerns
 * - Clean, readable, production-ready code
 *
 * Output Expectation:
 * - Generate complete TypeScript code files
 * - Ensure the system is ready to be compiled into an Android APK
 * - Keep the architecture extensible for future social media platforms
 */
