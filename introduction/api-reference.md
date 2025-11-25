# Components and API Reference

***

## Overview

An index of Luminova’s core libraries, components, and APIs, grouped by topic.

***

## Introduction

The Luminova Components and API Reference provides comprehensive documentation for the classes, methods, functions, properties, variables, and constants available across the framework's core libraries and modules. It serves as a technical reference for understanding and working with Luminova's APIs, including their functionality, usage, and supported features.

---

## Core Components

### Autoload

- [General Bootstrap](/boot/autoload.md): Initializes the framework with essential environment setup and core autoloaders for all application contexts.
- [HTTP Bootstrap](/boot/public.md): Entry point for handling web (HTTP) requests and initializing HTTP-specific services.
- [CLI Bootstrap](/boot/cli.md): Initializes the framework for command-line interface (CLI) usage, loading only CLI-relevant components.
- [Modules Factory](/boot/factory.md): Use factories to manage module creation and dependencies in a modular application architecture.
- [Custom Modules Service](/boot/service.md): Define and manage custom services within the application, facilitating easy module integration.

---

### Core Application

- [Abstract Application](/foundation-classes/abstract-core-application-class.md): Base application class providing lifecycle methods, context handling, and core bindings.
- [Abstract Functions](/foundation-classes/functions.md): Core helper functions for global utilities used throughout the framework.
- [Abstract Database Backup Connections](/abstract-classes/base-database-config.md): Class for managing automated database connection fallbacks.
- [Abstract Service Loader](/foundation-classes/services.md): Service container logic for managing and injecting dependencies across the application.
- [Application Service Kernel](/foundation-classes/abstract-service-kernel.md): Resolve framework services and override their factories.
- [Abstract Cronjob Tasks](/foundation-classes/cron-queue.md): Scheduler foundation for defining and executing recurring tasks.

---

### Configuration

- [AI Agent Configuration](/application-configurations/ai-agents.md): Define settings for AI agent providers, access tokens, and default model behavior.
- [API Requests Configurations](/application-configurations/api.md): Set request handling rules, allowed headers, API restrictions and more.
- [Browser Requests Configurations](/application-configurations/browser.md): Configure headers, user-agent detection, and browser-specific behaviors.
- [Client-Side Cookie Configurations](/application-configurations/cookie.md): Manage how cookies are sent, stored, and secured on the client side.
- [Cronjob Tasks Configurations](/application-configurations/cron-tasks.md): Define scheduled task intervals, execution rules, and handlers.
- [CSP Configurations](/security-validations/content-security-policy.md): Set up Content Security Policies for controlling allowed sources and scripts.
- [Cryptography Configuration](/application-configurations/encryption.md): Manage encryption driver, hashing algorithms, and cryptographic behaviors.
- [Filesystem Configurations](/application-configurations/file-permission.md): Configure file storage paths, permissions, and access rules.
- [IP Address Configurations](/application-configurations/ip-info.md): Control trusted IPs, blacklist/whitelist settings, and proxy detection API.
- [Mailer Configurations](/application-configurations/mailer.md): Set email transport methods, SMTP credentials, and message defaults.
- [Autoload Modules](/application-configurations/module.md): Register and enable modules and name alias that should be loaded at runtime.
- [Logger Configurations](/application-configurations/logger.md): Define log handler, auto-backup limit, default email template, and more.
- [Backend Session Configurations](/application-configurations/session.md): Handle session cookies, storage backends, and expiry rules.
- [Request Security Configurations](/application-configurations/security.md): Apply validation rules, CSRF protection, and request filters.
- [Database Fallback Configurations](/application-configurations/database.md): Set up credentials fallback database connection if default fails.
- [Service Registry Configurations](/application-configurations/service.md): Configure service modules and their initialization rules.
- [Sitemap Generator Configurations](/application-configurations/sitemap.md): Set generation frequency, default URLs, and robot directives.
- [SEO Schema Configuration](/application-configurations/structured-data.md): Define structured data (schema.org) templates and customization settings.
- [Cloud Storages Configurations](/application-configurations/storage.md): Set credentials and settings for S3, Azure, or other cloud storage providers.
- [Template Rendering Configurations](/application-configurations/template.md): Manage view rendering engines, paths, and caching behavior.

---

### Variables, Global Functions and Constants

- [Environment Variables](/global-helpers/environment-variables.md): Defines runtime environment variables for controlling app behavior and deployment modes.
- [Constants Variables](/global-helpers/global-defined-constants.md): Lists built-in framework constants used for system configuration and logic branching.
- [Global Procedural Functions](/global-helpers/global-polyfill-functions.md): Collection of helper functions accessible globally across the application.

---

### Routing

- [System Routing](/routing/routing-resolution-overview.md): Describes the default URL routing engine and how it maps requests to handlers.
- [Method-Level Route Attribute](/attributes/http-controller-method-scope-routes-attr.md): Attach specific route paths directly to controller methods using attributes.
- [Class Prefix Route Attribute](/attributes/http-class-scope-uri-prefix-attr.md): Limit a shared URI prefix for all routes within a controller class.
- [CLI Command Attribute](/attributes/cli-controller-method-scope-commands-attr.md): Register a routed CLI command on a controller method.
- [Class Error Route Attribute](/attributes/http-class-scope-error-attr.md): Set a custom error handler for route-specific `404` at the class level.
- [Routing Placeholder Patterns](/routing/dynamic-uri-segment-pattern-placeholder.md): Customize route parameters using defined pattern-based placeholders.
- [Method-Based Routing](/routing/method-based-routing-definition.md): Define routes programmatically in route files.
- [URI Segment Util](/routing/request-uri-segment-object.md): Utility for accessing parsed URI segments, paths, and base URLs.
- [Routing Method Dependency Injection](/routing/controllers-dependency-injection.md): Inject dependencies directly into route method parameters.
- [Routing Examples](/examples/http-routing-integration.md): Practical routing examples for common use cases and advanced routing scenarios.

---

### Controllers

- [Abstract Base HTTP Controller](/abstract-controller-classes/base-http-controllers.md): Core controller class for handling web (HTTP) requests with routing and response tools.
- [Abstract Base CLI Controller](/abstract-controller-classes/base-routable-cli-command-controllers.md): Base class for CLI commands, providing argument parsing and execution structure.
- [Abstract Base Database Model](/abstract-classes/base-database-models.md): Defines database interaction logic, including query building and model behavior.
- [Abstract Base Configuration](/abstract-classes/base-configs.md): Allows access and manipulation of configuration data in a structured way.
- [Abstract Base Email Template](/abstract-classes/base-email-templates.md): Base class for generating and sending templated emails using configured transports.
- [Abstract Base Session Handler](/abstract-classes/base-session-storage-handlers.md): Custom session management class for handling backend session storage and behavior.

---

### Templating

- [View Rendering](/templates/template-view-rendering.md): Manage rendering of view files and passing of data to templates.
- [Response Handling](/templates/template-response-handling.md): Encapsulate view output, content types, and status codes in response objects.
- [Core PHP Template](/templates/php-template-layout-engine.md): Use native PHP for layout rendering with basic inheritance and sectioning.
- [Smarty Template](/templates/smarty-template-extension.md): Integrate and use the Smarty templating engine for layout features.
- [Twig Template](/templates/twig-template-extension.md): Render templates using the Twig engine with logic separation.
- [Template Examples](/examples/template-view-integration.md): Examples showcasing how to structure and render views with different engines.

---

### Data Management

- [Database Drivers](/database-classes/native-pdo-mysqli-driver-connection-object.md): Overview of supported database engines like MySQL, SQLite, SQL Server, and Oracle.
- [Database Connection](/database-classes/establishing-connection.md): Class for establishing and managing database connections.
- [Database Builder ORM](/database-classes/query-builder.md): Fluent ORM for building and executing SQL queries.
- [Database Backup and Export](/database-classes/backup-export-manager.md): Tools for exporting and backing up databases.
- [Database Migration](/database-classes/migration-operation-class.md): Define and run versioned schema changes with `up/down` methods.
- [Database Seeding](/database-classes/seeding-operation-class.md): Seed your database with initial or test data for development and testing.
- [Database Schema (Blueprint)](/database-classes/table-schema-definition.md): Blueprint system for defining and modifying table structures.
- [Database Version Control](/database-classes/migration-seeder-version-controls.md): Track applied migrations and seeders.
- [Database Examples](/examples/database-integration.md): Practical usage examples for queries, models, migrations, and more.

---

### Caching

- [Filesystem Cache](/caching/file-cache.md): Store cache data on disk for persistence across requests.
- [Memory Cache](/caching/memcached-cache.md): Use in-memory storage (e.g., Memcached) for fast, volatile caching.
- [PSR Cache Pool](/caching/psr-6-cache-pool.md): PSR-6 compatible cache pool for flexible and interoperable caching.
- [PSR Simple Cache](/caching/psr-16-simple-cache.md): PSR-16 simple cache interface for lightweight, standardized caching.
- [Static View Content](/caching/view-template-caching.md): Cache rendered views and content fragments to reduce rendering time.
- [Cache Examples](/examples/cache-integration.md): Example scenarios for using different caching strategies effectively.

---

### Storage and Filesystem Management

- [Cloud Storages](/storages-files-directories/local-cloud-storage.md): Manage cloud-based storage providers like S3 and Azure Blob.
- [Local Filesystem Operations](/storages-files-directories/filesystem-operations.md): Utilities for handling files, paths, permissions, and metadata.
- [Private File Delivery](/storages-files-directories/file-renderer.md): Secure delivery of private or protected files using File Renderer class.
- [File Stream](/storages-files-directories/file-stream.md): Handle file stream.

---

### Incoming HTTP Requests

- [Incoming Request](/http-request-handling/request-object.md): Handles and parses incoming HTTP request data including methods, inputs, and URI.
- [Uploaded File Object](/http-request-handling/uploaded-file-object.md): Encapsulates uploaded files, including validation, size, and MIME type handling.
- [File Uploader](/http-request-handling/file-uploader.md): Handles uploaded files, validate file and upload to destination.
- [File Downloader](/http-request-handling/file-downloader.md): Handles client file downloads.
- [Request Headers](/http-request-handling/header-variables.md): Access and manage HTTP headers sent with client requests.
- [Request User-Agent](/http-request-handling/user-agent-detection.md): Extract and analyze the client's browser or device user-agent string.
- [Server Properties](/http-request-handling/server-variables.md): Read server-level information like host, port, protocol, and environment.
- [HTTP Status Codes](/http-request-handling/http-status-codes.md): Reference for standard HTTP status codes used across requests and responses.
- [PSR URIInterface Class](/http-clients/uri-object.md): PSR-7 compliant URI class for parsing and manipulating request URIs.
- [PSR Data Stream](/http-request-handling/response-message-stream.md): Stream data using PSR-7/PSR-17 compliant interfaces for file and network IO.

---

### Outgoing Network Request

- [Outgoing Request](/http-clients/http-clients-network-utility.md): Make HTTP requests to external APIs or services with customizable options.
- [Request Clients](/http-clients/http-client-drivers.md): Reusable client class for handling external API calls (e.g, `Novio`, `Guzzle`).
- [Request Client Config Options](/http-clients/http-client-options.md): Configuration options for fine-tuning outgoing request behavior.
- [PSR Response Message](/http-clients/http-client-response-object.md): Class representing HTTP responses from remote servers, with status, headers, and body.

---

### Cookies and Sessions

- [Client-Side Cookie Class](/cookies/cookie-handling.md): Create and manage client-side cookies with options for security and expiration.
- [Client Cookie Examples](/examples/cookie-integration.md): Real-world examples of how to use and structure cookie data.
- [Cookie File Jar](/cookies/cookie-filejar-handling.md): Store cookies persistently in a file-based "jar" across HTTP requests.
- [Backend Session Class](/sessions/session-handling.md): Handle server-side session management with advanced control.
- [Database Session Handler](/sessions/database-session-handler.md): Store session data securely in a database backend.
- [Filesystem Session Handler](/sessions/filesystem-session-handler.md): Persist sessions to the filesystem with configurable paths.
- [Backend Session Examples](/examples/session-integration.md): Practical examples demonstrating backend session operations and configurations.

---

### Security and Encryption

- [CSRF Protection](/security-validations/csrf-protection.md): Prevent cross-site request forgery attacks by generating and validating CSRF tokens.
- [TOTP Authenticator](/security-validations/totp-authentication.md): Time-based One-Time Password (TOTP) system for two-factor authentication.
- [TOTP Google Client](/security-validations/totp-client-integrations.md): Google authenticator client integration for verifying and submitting TOTP codes.
- [Input Validation (Rule-Based)](/security-validations/input-validation.md): Rule-based system for validating incoming data with custom rules.
- [JWT Authentication](/security-validations/jwt-authentication.md): Secure user authentication using JSON Web Tokens with expiration and claim support.
- [Rate Limiter](/security-validations/rate-limiting.md): Throttle incoming requests to protect endpoints from abuse and overload.
- [Security Examples](/examples/security-integration.md): Code examples demonstrating various security features and use cases.
- [Crypter Integration](/encryptions/crypter.md): Simple encryption/decryption layer for strings and sensitive data.
- [Encryption Drivers](/encryptions/encryption-driver.md): Driver-based encryption using OpenSSL, Sodium, or custom implementations.
- [Encryption Examples](/examples/encryptions-integration.md): Sample usage of cryptographic functions for secure data handling.

---

### Languages

- [Translation Integration](/localizations/application-text-translation.md): Manage and load multilingual content using key-based language files.

---

### SEO Optimization

- [Schema Object Integration](/url-audits-seo-tools/embedding-structured-data.md): Enhance webpage SEO with structured data using schema.org vocabulary.
- [Sitemap Generator](/url-audits-seo-tools/sitemap-generator.md): Automatically generate XML sitemaps to improve site indexing and discoverability.
- [Links Audit](/url-audits-seo-tools/broken-url-audit.md): Crawl the application and report links the crawler could not use.
- [SEO Examples](/examples/seo-integrations.md): Sample implementations for structured data, meta tags, and sitemaps.

---

### Utility Classes

- [Event Emitter](/utilities/events.md): Manage and dispatch custom events with observers for asynchronous or synchronous operations.
- [Async & Task Queue](/background-tasks/database-task-queue.md): Handle asynchronous tasks in a queued system for better flow control and prioritization.
- [Fiber Async & Await](/components/async-await-fiber.md): Leverage PHP fibers for async programming with `await` and `async` feature.
- [Promise Object](/promise-object-resolvers/resolving-promise.md): Work with promises for deferred execution and handling asynchronous results.
- [Pipe Chain Execution](/utilities/pipe-function-chains.md): Chain a series of operations or tasks into a single flow for cleaner code.
- [Async Timeout Intervals](/datetime/timeouts-intervals.md): Schedule and manage timed asynchronous operations with delay and interval handling.
- [Command Process Executor](/utilities/process.md): Execute and manage system commands or processes.
- [Array Util](/components/array-object.md): Helper functions for common array operations like filtering, mapping, and merging.
- [Lazy Load Object](/components/lazy-object.md): Implement lazy-loaded objects that only initialize when accessed, improving performance.
- [String Listifier](/components/string-listification.md): Manipulating strings for searching, storing or converting to array.
- [IP Addresses](/http-request-handling/client-ip-address.md): Http Utility for handling request client IP addresses, including validation and conversion.
- [Basic Math](/utilities/math-operations.md): Simple mathematical functions such as addition, subtraction, and rounding.
- [Common Helpers](/utilities/common-helpers.md): An index of utilities for text processing, value validation, masking, and more.
- [Input Escaper](/security-validations/input-escaping.md): Safely escape user inputs to prevent injection attacks and ensure proper encoding.
- [SMTP & Email Template](/mailer/email.md): Handle SMTP connections and email template rendering for sending emails.
- [OpenAI Model Integration](/ai-agents/openai-agent.md): Integrate OpenAI's models for natural language processing tasks.
- [AI Model Helper](/ai-agents/ai-models-backed-enum.md): Utilities to facilitate the integration and usage of custom AI models.

---

### Date and Time

- [Date & Time Immutable](/datetime/datetime-immutable.md): Immutable date and time object with full support for time zone manipulation and formatting.
- [Time-Based Tasks](/datetime/time-based-tasks-validation.md): Utilities for checking date and time conditions for tasks.

---

### HTML and XHTML Builder

- [Base Document Builder](/html-documents/document-builder.md): Build the structure of a basic HTML or XHTML document.
- [XML/XHTML Builder](/html-documents/xhtml-builder.md): Build XML and XHTML markup, including elements and attributes.
- [XML/XHTML Builder Examples](/examples/xhtml-builder.md): Practical examples of how to use the XML/XHTML builder for common tasks.
- [Input Form Builder](/html-documents/form-builder.md): Generate form input fields, such as text, radio, and select elements, with custom attributes.
- [Input Form Builder Examples](/examples/html-form-inputs-builder.md): Example code demonstrating how to build input forms using the form builder.

---

### Logging

- [Static Logger Class](/error-logging/logger-utility.md): A logging class that offers static methods for writing logs to various destination, including `telegram` and `email`.
- [Aware Logger](/error-logging/logger-aware.md): A logger that integrates with different parts of the system, capturing detailed information about context and behavior.
- [NovaLogger Class](/error-logging/nova-logger.md): A specialized logger class designed to provide advanced features such as backup, performance login and more.
- [Log Levels](/error-logging/log-levels.md): Defines the different levels of logging.

---

### Tasks

- [CronJob Tasks Scheduling](/background-tasks/filesystem-task-scheduling.md): Schedule tasks to run at specified intervals, using cron-like syntax for flexibility.
- [CronJob Tasks Execution](/background-tasks/filesystem-task-queue.md): Manage the execution of scheduled cron jobs, including handling errors and retries.

---

### Notifications

- [Firebase Cloud Messaging](/notifications/firebase.md): Integrate Firebase Cloud Messaging to send push notifications to web and mobile clients.
- [Cloud Message Model](/notifications/message.md): A model for structuring messages to be sent through various notification services.
- [Notification Examples](/examples/push-notification-integration.md): Example use cases for different notification types and sending methods.

---

### HMVC Architecture

- [HMVC Design Pattern](/introduction/hmvc-architecture.md): Understand the Hierarchical Model-View-Controller (HMVC) design pattern for building modular and scalable applications.

---

### Interface and Exception Classes

- [Interface Classes](/interfaces/classes.md): A guide to the use of interface classes for defining contracts and ensuring consistent implementation.
- [Exception Handling & Classes](/error-handling/exception-handling.md): Learn how exceptions are handled in Luminova, with a focus on custom exception classes and error management.

---

### Error Handling and Debugging

- [Exception & Error Codes](/error-handling/error-codes.md): A reference for understanding and utilizing error codes within the Luminova framework to handle issues effectively.
- [Global Error Controller](/error-handling/http-error-controllers-handler.md): Centralized error management for catching and displaying errors throughout your application.
- [Application Debugging](/error-handling/error-debugging.md): Tools and strategies for debugging your application, including enabling debug mode and inspecting logs.

---

### Command Line Tools

- [Novakit Commands](/cli-tools/novakit-commands.md): Access a collection of commands in the Novakit toolset for enhancing command-line development.
- [PHP Development Server](/php-development-server/novakit-php-server.md): Running a built-in PHP development server for local application testing and debugging.
- [Command Helper Class (Terminal)](/cli-tools/terminal-io-utility.md): A class providing utility methods for working with the terminal, including handling input/output.
- [Command Text Util](/cli-tools/text-formatting-utility.md): Utilize text utilities for formatting and managing output within command-line applications.
- [Command Color Util](/cli-tools/color-formatting-utility.md): Enhance command-line output with color formatting for better readability and user interaction.
- [Command Ascii Image Art](/cli-tools/ascii-image-drawing.md): Generate ASCII art images for visual representation within command-line applications.
- [Command Examples](/examples/novakit-command-usages.md): Practical examples showcasing how to use the available command-line tools and utilities effectively.

---

### Real-Time Communication

- [HTTP Socket Server](/http-socket-server/real-time-communication.md): Run a CLI socket listener and register HTTP request handlers.
- [HTTP Socket Server Examples](/examples/http-socket-server-integration.md): Example implementations and use cases for the HTTP socket server in real-time applications.