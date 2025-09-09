# Node.js Cheat Sheet

A comprehensive reference for Node.js - a JavaScript runtime built on Chrome's V8 JavaScript engine for building server-side applications.

---

## Table of Contents
- [Installation and Setup](#installation-and-setup)
- [Core Modules](#core-modules)
- [File System Operations](#file-system-operations)
- [HTTP Server](#http-server)
- [Modules and Exports](#modules-and-exports)
- [NPM Package Management](#npm-package-management)
- [Asynchronous Programming](#asynchronous-programming)
- [Streams](#streams)
- [Events](#events)
- [Process and Environment](#process-and-environment)
- [Error Handling](#error-handling)
- [Testing](#testing)
- [Performance and Debugging](#performance-and-debugging)
- [Best Practices](#best-practices)

---

## Installation and Setup

### Installation
```bash
# Install Node.js (includes npm)
# Download from https://nodejs.org

# Check versions
node --version
npm --version

# Using Node Version Manager (NVM)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
nvm install node
nvm use node
nvm list

# Create new project
mkdir my-node-app
cd my-node-app
npm init -y
```

### Basic Node.js Application
```javascript
// app.js
console.log('Hello, Node.js!');

// Run the application
// node app.js
```

## Core Modules

### Common Core Modules
```javascript
// File system module
const fs = require('fs');
const fsPromises = require('fs').promises;

// Path module
const path = require('path');

// HTTP module
const http = require('http');

// URL module
const url = require('url');

// Crypto module
const crypto = require('crypto');

// OS module
const os = require('os');

// Utilities
const util = require('util');

// Query string
const querystring = require('querystring');
```

## File System Operations

### Reading and Writing Files
```javascript
const fs = require('fs');
const fsPromises = require('fs').promises;

// Synchronous file operations
try {
  const data = fs.readFileSync('file.txt', 'utf8');
  console.log(data);
} catch (err) {
  console.error('Error reading file:', err);
}

// Write file synchronously
try {
  fs.writeFileSync('output.txt', 'Hello, World!');
  console.log('File written successfully');
} catch (err) {
  console.error('Error writing file:', err);
}

// Asynchronous file operations with callbacks
fs.readFile('file.txt', 'utf8', (err, data) => {
  if (err) {
    console.error('Error reading file:', err);
    return;
  }
  console.log(data);
});

fs.writeFile('output.txt', 'Hello, World!', (err) => {
  if (err) {
    console.error('Error writing file:', err);
    return;
  }
  console.log('File written successfully');
});

// Promise-based file operations
async function fileOperations() {
  try {
    // Read file
    const data = await fsPromises.readFile('file.txt', 'utf8');
    console.log(data);
    
    // Write file
    await fsPromises.writeFile('output.txt', 'Hello, World!');
    console.log('File written successfully');
    
    // Check if file exists
    try {
      await fsPromises.access('file.txt');
      console.log('File exists');
    } catch {
      console.log('File does not exist');
    }
    
    // Get file stats
    const stats = await fsPromises.stat('file.txt');
    console.log('File size:', stats.size);
    console.log('Is directory:', stats.isDirectory());
    
    // List directory contents
    const files = await fsPromises.readdir('.');
    console.log('Files:', files);
    
    // Create directory
    await fsPromises.mkdir('new-directory', { recursive: true });
    
  } catch (error) {
    console.error('File operation error:', error);
  }
}

fileOperations();
```

### Directory Operations
```javascript
const fs = require('fs');
const path = require('path');

// Create directory
fs.mkdir('new-dir', { recursive: true }, (err) => {
  if (err) console.error(err);
  else console.log('Directory created');
});

// Remove directory
fs.rmdir('old-dir', { recursive: true }, (err) => {
  if (err) console.error(err);
  else console.log('Directory removed');
});

// Watch for file changes
fs.watchFile('file.txt', (curr, prev) => {
  console.log('File changed');
});

// Watch directory for changes
fs.watch('.', (eventType, filename) => {
  console.log(`Event: ${eventType}, File: ${filename}`);
});
```

## HTTP Server

### Basic HTTP Server
```javascript
const http = require('http');
const url = require('url');
const querystring = require('querystring');

const server = http.createServer((req, res) => {
  const parsedUrl = url.parse(req.url, true);
  const path = parsedUrl.pathname;
  const query = parsedUrl.query;
  const method = req.method;
  
  // Set CORS headers
  res.setHeader('Access-Control-Allow-Origin', '*');
  res.setHeader('Access-Control-Allow-Methods', 'GET, POST, PUT, DELETE');
  res.setHeader('Access-Control-Allow-Headers', 'Content-Type');
  
  // Basic routing
  if (path === '/' && method === 'GET') {
    res.writeHead(200, { 'Content-Type': 'text/html' });
    res.end('<h1>Welcome to Node.js Server</h1>');
    
  } else if (path === '/api/users' && method === 'GET') {
    res.writeHead(200, { 'Content-Type': 'application/json' });
    res.end(JSON.stringify([
      { id: 1, name: 'John Doe' },
      { id: 2, name: 'Jane Smith' }
    ]));
    
  } else if (path === '/api/users' && method === 'POST') {
    let body = '';
    req.on('data', chunk => {
      body += chunk.toString();
    });
    
    req.on('end', () => {
      try {
        const userData = JSON.parse(body);
        // Process user data
        res.writeHead(201, { 'Content-Type': 'application/json' });
        res.end(JSON.stringify({ message: 'User created', user: userData }));
      } catch (error) {
        res.writeHead(400, { 'Content-Type': 'application/json' });
        res.end(JSON.stringify({ error: 'Invalid JSON' }));
      }
    });
    
  } else {
    res.writeHead(404, { 'Content-Type': 'text/plain' });
    res.end('404 Not Found');
  }
});

const PORT = process.env.PORT || 3000;
server.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

### HTTPS Server
```javascript
const https = require('https');
const fs = require('fs');

const options = {
  key: fs.readFileSync('private-key.pem'),
  cert: fs.readFileSync('certificate.pem')
};

const server = https.createServer(options, (req, res) => {
  res.writeHead(200);
  res.end('Secure server running');
});

server.listen(443, () => {
  console.log('HTTPS Server running on port 443');
});
```

## Modules and Exports

### CommonJS Module System
```javascript
// math.js - Module exports
function add(a, b) {
  return a + b;
}

function subtract(a, b) {
  return a - b;
}

const PI = 3.14159;

// Export multiple items
module.exports = {
  add,
  subtract,
  PI
};

// Or export individual items
exports.multiply = (a, b) => a * b;
exports.divide = (a, b) => a / b;

// Export as default
module.exports = add;
```

```javascript
// app.js - Module imports
const math = require('./math');
const { add, subtract, PI } = require('./math');
const path = require('path'); // Core module

console.log(math.add(5, 3));
console.log(subtract(10, 4));
console.log(PI);
```

### ES6 Modules (with .mjs extension or "type": "module")
```javascript
// math.mjs
export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

export const PI = 3.14159;

export default function multiply(a, b) {
  return a * b;
}
```

```javascript
// app.mjs
import multiply, { add, subtract, PI } from './math.mjs';
import * as math from './math.mjs';

console.log(add(5, 3));
console.log(multiply(4, 5));
```

## NPM Package Management

### Package.json Configuration
```json
{
  "name": "my-node-app",
  "version": "1.0.0",
  "description": "A Node.js application",
  "main": "app.js",
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js",
    "test": "jest",
    "build": "webpack --mode=production",
    "lint": "eslint ."
  },
  "dependencies": {
    "express": "^4.18.0",
    "lodash": "^4.17.21"
  },
  "devDependencies": {
    "nodemon": "^2.0.15",
    "jest": "^27.5.1",
    "eslint": "^8.10.0"
  },
  "engines": {
    "node": ">=14.0.0",
    "npm": ">=6.0.0"
  },
  "keywords": ["node", "express", "api"],
  "author": "Your Name",
  "license": "MIT"
}
```

### NPM Commands
```bash
# Install dependencies
npm install
npm i

# Install specific package
npm install express
npm install --save-dev nodemon

# Install globally
npm install -g nodemon

# Update packages
npm update
npm outdated

# Remove package
npm uninstall express

# List installed packages
npm list
npm list --global

# NPM scripts
npm start
npm test
npm run dev

# Publish package
npm login
npm publish

# Check for security vulnerabilities
npm audit
npm audit fix
```

## Asynchronous Programming

### Callbacks
```javascript
const fs = require('fs');

// Callback pattern
function readFileCallback(filename, callback) {
  fs.readFile(filename, 'utf8', (err, data) => {
    if (err) {
      callback(err, null);
    } else {
      callback(null, data);
    }
  });
}

readFileCallback('file.txt', (err, data) => {
  if (err) {
    console.error('Error:', err);
  } else {
    console.log('Data:', data);
  }
});
```

### Promises
```javascript
const fs = require('fs').promises;
const util = require('util');

// Promisify callback-based functions
const readFile = util.promisify(require('fs').readFile);

// Promise-based function
function readFilePromise(filename) {
  return fs.readFile(filename, 'utf8');
}

// Using promises
readFilePromise('file.txt')
  .then(data => {
    console.log('Data:', data);
    return data.toUpperCase();
  })
  .then(upperData => {
    console.log('Upper data:', upperData);
  })
  .catch(err => {
    console.error('Error:', err);
  });

// Promise.all for concurrent operations
Promise.all([
  readFilePromise('file1.txt'),
  readFilePromise('file2.txt'),
  readFilePromise('file3.txt')
])
.then(results => {
  console.log('All files read:', results);
})
.catch(err => {
  console.error('Error reading files:', err);
});
```

### Async/Await
```javascript
const fs = require('fs').promises;

async function processFiles() {
  try {
    // Sequential operations
    const data1 = await fs.readFile('file1.txt', 'utf8');
    const data2 = await fs.readFile('file2.txt', 'utf8');
    
    console.log('File 1:', data1);
    console.log('File 2:', data2);
    
    // Concurrent operations
    const [result1, result2, result3] = await Promise.all([
      processFile('file1.txt'),
      processFile('file2.txt'),
      processFile('file3.txt')
    ]);
    
    return { result1, result2, result3 };
    
  } catch (error) {
    console.error('Error processing files:', error);
    throw error;
  }
}

async function processFile(filename) {
  const data = await fs.readFile(filename, 'utf8');
  return data.trim().toUpperCase();
}

// Using async function
(async () => {
  try {
    const results = await processFiles();
    console.log('Results:', results);
  } catch (error) {
    console.error('Main error:', error);
  }
})();
```

## Streams

### Readable Streams
```javascript
const fs = require('fs');
const { Readable } = require('stream');

// File stream
const readStream = fs.createReadStream('large-file.txt', { encoding: 'utf8' });

readStream.on('data', (chunk) => {
  console.log('Received chunk:', chunk.length, 'characters');
});

readStream.on('end', () => {
  console.log('File read complete');
});

readStream.on('error', (err) => {
  console.error('Stream error:', err);
});

// Custom readable stream
class NumberStream extends Readable {
  constructor(options) {
    super(options);
    this.current = 0;
  }

  _read() {
    if (this.current < 10) {
      this.push(`Number: ${this.current}\n`);
      this.current++;
    } else {
      this.push(null); // End stream
    }
  }
}

const numberStream = new NumberStream();
numberStream.on('data', chunk => console.log(chunk.toString()));
```

### Writable Streams
```javascript
const fs = require('fs');
const { Writable } = require('stream');

// File write stream
const writeStream = fs.createWriteStream('output.txt');

writeStream.write('Hello, ');
writeStream.write('World!');
writeStream.end();

writeStream.on('finish', () => {
  console.log('Write complete');
});

// Custom writable stream
class UpperCaseStream extends Writable {
  _write(chunk, encoding, callback) {
    const upperChunk = chunk.toString().toUpperCase();
    process.stdout.write(upperChunk);
    callback();
  }
}

const upperStream = new UpperCaseStream();
upperStream.write('hello world\n');
```

### Transform Streams
```javascript
const { Transform } = require('stream');

class JSONParseStream extends Transform {
  constructor(options) {
    super({ objectMode: true, ...options });
  }

  _transform(chunk, encoding, callback) {
    try {
      const obj = JSON.parse(chunk.toString());
      this.push(obj);
      callback();
    } catch (error) {
      callback(error);
    }
  }
}

// Pipeline
const fs = require('fs');

fs.createReadStream('data.json')
  .pipe(new JSONParseStream())
  .on('data', (obj) => {
    console.log('Parsed object:', obj);
  })
  .on('error', (err) => {
    console.error('Pipeline error:', err);
  });
```

## Events

### EventEmitter
```javascript
const EventEmitter = require('events');

class MyEmitter extends EventEmitter {}

const myEmitter = new MyEmitter();

// Add listeners
myEmitter.on('event', (data) => {
  console.log('Event received:', data);
});

myEmitter.on('error', (err) => {
  console.error('Error:', err);
});

// One-time listener
myEmitter.once('special', () => {
  console.log('Special event occurred (once)');
});

// Emit events
myEmitter.emit('event', { message: 'Hello' });
myEmitter.emit('special');
myEmitter.emit('error', new Error('Something went wrong'));

// Remove listeners
const listener = (data) => console.log('Listener:', data);
myEmitter.on('test', listener);
myEmitter.removeListener('test', listener);

// Custom event-driven class
class FileProcessor extends EventEmitter {
  processFile(filename) {
    this.emit('start', filename);
    
    // Simulate processing
    setTimeout(() => {
      if (Math.random() > 0.5) {
        this.emit('complete', { filename, result: 'Success' });
      } else {
        this.emit('error', new Error('Processing failed'));
      }
    }, 1000);
  }
}

const processor = new FileProcessor();
processor.on('start', (filename) => console.log('Processing:', filename));
processor.on('complete', (data) => console.log('Completed:', data));
processor.on('error', (err) => console.error('Error:', err));

processor.processFile('document.txt');
```

## Process and Environment

### Process Object
```javascript
// Command line arguments
console.log('Arguments:', process.argv);
console.log('Node path:', process.argv[0]);
console.log('Script path:', process.argv[1]);
console.log('User args:', process.argv.slice(2));

// Environment variables
console.log('Environment:', process.env.NODE_ENV);
console.log('Port:', process.env.PORT || 3000);

// Process information
console.log('Process ID:', process.pid);
console.log('Platform:', process.platform);
console.log('Architecture:', process.arch);
console.log('Node version:', process.version);

// Working directory
console.log('Current directory:', process.cwd());
process.chdir('/path/to/directory');

// Memory usage
console.log('Memory usage:', process.memoryUsage());

// CPU usage
console.log('CPU usage:', process.cpuUsage());

// Process events
process.on('exit', (code) => {
  console.log('Process exiting with code:', code);
});

process.on('uncaughtException', (err) => {
  console.error('Uncaught exception:', err);
  process.exit(1);
});

process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled rejection at:', promise, 'reason:', reason);
  process.exit(1);
});

// Graceful shutdown
process.on('SIGINT', () => {
  console.log('Received SIGINT, shutting down gracefully');
  process.exit(0);
});

process.on('SIGTERM', () => {
  console.log('Received SIGTERM, shutting down gracefully');
  process.exit(0);
});
```

### Environment Configuration
```javascript
// .env file support (requires dotenv package)
require('dotenv').config();

const config = {
  port: process.env.PORT || 3000,
  dbUrl: process.env.DATABASE_URL || 'mongodb://localhost:27017/myapp',
  jwtSecret: process.env.JWT_SECRET || 'default-secret',
  nodeEnv: process.env.NODE_ENV || 'development'
};

// Configuration by environment
const envConfig = {
  development: {
    debug: true,
    logLevel: 'debug'
  },
  production: {
    debug: false,
    logLevel: 'error'
  },
  test: {
    debug: false,
    logLevel: 'silent'
  }
};

const currentConfig = {
  ...config,
  ...envConfig[config.nodeEnv]
};

module.exports = currentConfig;
```

## Error Handling

### Error Types and Handling
```javascript
// Custom error classes
class ValidationError extends Error {
  constructor(message, field) {
    super(message);
    this.name = 'ValidationError';
    this.field = field;
  }
}

class DatabaseError extends Error {
  constructor(message, code) {
    super(message);
    this.name = 'DatabaseError';
    this.code = code;
  }
}

// Error handling patterns
function processUser(userData) {
  try {
    if (!userData.email) {
      throw new ValidationError('Email is required', 'email');
    }
    
    if (!userData.email.includes('@')) {
      throw new ValidationError('Invalid email format', 'email');
    }
    
    // Process user
    return { success: true, user: userData };
    
  } catch (error) {
    if (error instanceof ValidationError) {
      console.error(`Validation error in field ${error.field}: ${error.message}`);
    } else {
      console.error('Unexpected error:', error);
    }
    throw error;
  }
}

// Async error handling
async function fetchUserData(userId) {
  try {
    const response = await fetch(`/api/users/${userId}`);
    
    if (!response.ok) {
      throw new Error(`HTTP ${response.status}: ${response.statusText}`);
    }
    
    const userData = await response.json();
    return userData;
    
  } catch (error) {
    if (error.name === 'TypeError' && error.message.includes('fetch')) {
      throw new Error('Network error: Unable to fetch user data');
    }
    throw error;
  }
}

// Global error handlers
process.on('uncaughtException', (error) => {
  console.error('Uncaught Exception:', error);
  // Log error to external service
  process.exit(1);
});

process.on('unhandledRejection', (reason, promise) => {
  console.error('Unhandled Promise Rejection:', reason);
  // Log error to external service
  process.exit(1);
});
```

## Testing

### Basic Testing with Built-in Assert
```javascript
const assert = require('assert');

function add(a, b) {
  return a + b;
}

// Basic assertions
assert.strictEqual(add(2, 3), 5);
assert.strictEqual(typeof add(1, 1), 'number');
assert.throws(() => add(), TypeError);

console.log('All tests passed!');
```

### Testing with Jest
```javascript
// math.js
function add(a, b) {
  return a + b;
}

function divide(a, b) {
  if (b === 0) throw new Error('Division by zero');
  return a / b;
}

module.exports = { add, divide };

// math.test.js
const { add, divide } = require('./math');

describe('Math functions', () => {
  test('adds 1 + 2 to equal 3', () => {
    expect(add(1, 2)).toBe(3);
  });

  test('divides 6 by 2 to equal 3', () => {
    expect(divide(6, 2)).toBe(3);
  });

  test('throws error on division by zero', () => {
    expect(() => divide(5, 0)).toThrow('Division by zero');
  });
});

// Async testing
async function fetchData() {
  return Promise.resolve('data');
}

test('async data fetch', async () => {
  const data = await fetchData();
  expect(data).toBe('data');
});
```

## Performance and Debugging

### Performance Monitoring
```javascript
const { performance, PerformanceObserver } = require('perf_hooks');

// Measure performance
const start = performance.now();

// Some operation
for (let i = 0; i < 1000000; i++) {
  Math.sqrt(i);
}

const end = performance.now();
console.log(`Operation took ${end - start} milliseconds`);

// Performance marks
performance.mark('start-operation');
// ... operation
performance.mark('end-operation');
performance.measure('operation-duration', 'start-operation', 'end-operation');

// Performance observer
const obs = new PerformanceObserver((list) => {
  const entries = list.getEntries();
  entries.forEach((entry) => {
    console.log(`${entry.name}: ${entry.duration}ms`);
  });
});
obs.observe({ entryTypes: ['measure'] });
```

### Debugging
```javascript
// Debug module (npm install debug)
const debug = require('debug')('app');

debug('Application starting');
debug('Configuration loaded: %O', config);

// Console debugging
console.log('Info:', data);
console.error('Error:', error);
console.warn('Warning:', warning);
console.table(arrayData);
console.time('operation');
// ... operation
console.timeEnd('operation');

// Node.js built-in debugger
// Run with: node --inspect app.js
debugger; // Breakpoint

// Profiling
// Run with: node --prof app.js
// Analyze with: node --prof-process isolate-*.log
```

## Best Practices

### Project Structure
```
project/
├── src/
│   ├── controllers/
│   ├── models/
│   ├── services/
│   ├── middleware/
│   ├── routes/
│   └── utils/
├── tests/
├── config/
├── public/
├── package.json
├── .env
├── .gitignore
└── README.md
```

### Code Quality
```javascript
// Use strict mode
'use strict';

// Environment configuration
const isDevelopment = process.env.NODE_ENV === 'development';
const isProduction = process.env.NODE_ENV === 'production';

// Error handling middleware
function errorHandler(error, req, res, next) {
  console.error(error.stack);
  
  if (isProduction) {
    res.status(500).json({ error: 'Something went wrong' });
  } else {
    res.status(500).json({
      error: error.message,
      stack: error.stack
    });
  }
}

// Graceful shutdown
function gracefulShutdown(server) {
  process.on('SIGTERM', () => {
    console.log('SIGTERM received, shutting down gracefully');
    server.close(() => {
      console.log('Process terminated');
    });
  });
}

// Input validation
function validateEmail(email) {
  const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
  return emailRegex.test(email);
}

// Security headers
function setSecurityHeaders(req, res, next) {
  res.setHeader('X-Content-Type-Options', 'nosniff');
  res.setHeader('X-Frame-Options', 'DENY');
  res.setHeader('X-XSS-Protection', '1; mode=block');
  next();
}
```

### Memory Management
```javascript
// Avoid memory leaks
function processLargeDataset(data) {
  // Process in chunks
  const chunkSize = 1000;
  
  for (let i = 0; i < data.length; i += chunkSize) {
    const chunk = data.slice(i, i + chunkSize);
    processChunk(chunk);
    
    // Allow garbage collection
    if (i % 10000 === 0) {
      global.gc && global.gc();
    }
  }
}

// Clear intervals and timeouts
const interval = setInterval(() => {}, 1000);
process.on('exit', () => {
  clearInterval(interval);
});
```

---

## Development Tools

| Tool | Purpose | Installation |
|------|---------|-------------|
| nodemon | Auto-restart on file changes | `npm install -g nodemon` |
| PM2 | Process manager | `npm install -g pm2` |
| ESLint | Code linting | `npm install -g eslint` |
| Prettier | Code formatting | `npm install -g prettier` |
| Jest | Testing framework | `npm install jest` |

## Deployment

### Production Setup
```bash
# Set production environment
export NODE_ENV=production

# Use PM2 for process management
pm2 start app.js --name "my-app"
pm2 startup
pm2 save

# Docker deployment
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 3000
CMD ["node", "app.js"]
```

---

## Resources
- [Official Node.js Documentation](https://nodejs.org/en/docs/)
- [NPM Registry](https://www.npmjs.com)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)
- [Express.js Framework](https://expressjs.com)
- [Node.js Design Patterns](https://www.nodejsdesignpatterns.com)

---
*Originally compiled from various sources. Contributions welcome!*