This wiki provides an overview of the libraries used in the **Construction Companion Backend** project, including their purpose and functionality. The project is built using **Node.js**, **TypeScript**, and incorporates several dependencies and development tools to streamline development and ensure a robust backend.

---

## **Dependencies**

### **1. express**
- **Version:** ^4.21.2
- **Purpose:**  
  Express is a fast, unopinionated web framework for Node.js. It is used to build APIs and handle HTTP requests and responses efficiently.
- **Usage in Project:**  
  Serves as the backbone of the server, managing routing and middleware for the application.

### **2. body-parser**
- **Version:** ^1.20.3
- **Purpose:**  
  Middleware to parse incoming request bodies in a middleware before handling them. It supports various formats like JSON and URL-encoded data.
- **Usage in Project:**  
  Handles parsing of request payloads, particularly JSON data, in API endpoints.

### **3. cors**
- **Version:** ^2.8.5
- **Purpose:**  
  Middleware to enable Cross-Origin Resource Sharing (CORS), allowing the backend to handle requests from different domains.
- **Usage in Project:**  
  Ensures secure communication between the backend and frontend by enabling CORS for client requests.

### **4. dotenv**
- **Version:** ^16.4.7
- **Purpose:**  
  Loads environment variables from a `.env` file into `process.env`. This ensures sensitive information like database credentials and API keys are not hardcoded.
- **Usage in Project:**  
  Manages environment variables such as OracleDB credentials and server configurations.

### **5. oracledb**
- **Version:** ^6.7.0
- **Purpose:**  
  Oracle Database Node.js Driver for connecting to Oracle databases, executing queries, and managing database transactions.
- **Usage in Project:**  
  Enables interaction with the Oracle database, including CRUD operations for backend data storage.

---

## **DevDependencies**

### **1. typescript**
- **Version:** ^5.7.2
- **Purpose:**  
  A superset of JavaScript that adds static typing, enabling better tooling and error detection during development.
- **Usage in Project:**  
  Core language for writing the backend, providing type safety and improved code maintainability.

### **2. ts-node**
- **Version:** ^10.9.2
- **Purpose:**  
  A TypeScript execution environment for Node.js. It enables running TypeScript files directly without needing a build step.
- **Usage in Project:**  
  Simplifies development by allowing the server to run TypeScript code directly during development.

### **3. @types/express**
- **Version:** ^4.17.17
- **Purpose:**  
  TypeScript definitions for Express, providing type annotations and IntelliSense for Express methods and objects.
- **Usage in Project:**  
  Enhances TypeScript support for Express-based development.

### **4. @types/node**
- **Version:** ^22.10.1
- **Purpose:**  
  TypeScript definitions for Node.js, enabling accurate typing for Node.js APIs like `fs`, `http`, and `process`.
- **Usage in Project:**  
  Provides type safety and IntelliSense for Node.js APIs.

### **5. @types/cors**
- **Version:** ^2.8.17
- **Purpose:**  
  TypeScript definitions for the `cors` library.
- **Usage in Project:**  
  Adds type safety and IntelliSense for CORS configurations.

### **6. @types/dotenv**
- **Version:** ^6.1.1
- **Purpose:**  
  TypeScript definitions for the `dotenv` library.
- **Usage in Project:**  
  Ensures proper type checking for environment variables loaded using `dotenv`.

### **7. @types/oracledb**
- **Version:** ^6.5.2
- **Purpose:**  
  TypeScript definitions for the `oracledb` library.
- **Usage in Project:**  
  Provides type safety for OracleDB operations and integrations.

---

## **Scripts**

### **1. `build`**
- **Command:** `tsc`
- **Purpose:**  
  Compiles TypeScript files into JavaScript for production use.

### **2. `start`**
- **Command:** `npx ts-node src/server.ts`
- **Purpose:**  
  Runs the server using `ts-node` in production.

### **3. `dev`**
- **Command:** `npx ts-node src/server.ts`
- **Purpose:**  
  Runs the server in development mode with TypeScript execution support.

---

## **Key Highlights**
- **TypeScript-first Development:** The backend is developed entirely in TypeScript, leveraging strong typing and modern features.
- **OracleDB Integration:** Using `oracledb` for seamless communication with Oracle databases.
- **Environment Configurations:** Managed using `dotenv`, ensuring sensitive information is secure.
- **Development Workflow:** Simplified using `ts-node` for running TypeScript code directly.

---

This setup ensures a robust, scalable, and maintainable backend architecture, leveraging modern tools and libraries for optimal performance.