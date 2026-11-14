# KONGALI-POS — Installation & Configuration

## 1. Requirements

- Linux, Ubuntu, or WSL
- Node.js
- npm
- Git

## 2. Clone Repository

```bash
git clone https://github.com/kongali1720/KONG-POS.git
cd KONG-POS
```

## 3. Install Dependencies

```bash
npm install
```

## 4. Start Development Server

```bash
npm start
```

The default application port is `3050`.

Open:

http://localhost:3050

## 5. Project Structure

```text
KONG-POS/
├── server.js
├── package.json
├── package-lock.json
├── db.json
├── API.md
├── README.md
├── LICENSE
├── SECURITY.md
├── CONTRIBUTING.md
├── __tests__/
└── public/
    └── index.html
```

## 6. Configuration

The current application uses environment configuration for the server port.

Example:

```bash
PORT=3050 npm start
```

Do not place production credentials, private keys, or payment secrets in source code.

## 7. Development Notes

The current sample operator PINs and payment configuration are development examples only.

Before production deployment, implement secure credential hashing, environment-based secrets, proper session management, and persistent transactional storage.

## 8. Troubleshooting

Check Node.js:

```bash
node --version
npm --version
```

Check port:

```bash
ss -ltnp | grep 3050
```

Check application syntax:

```bash
node --check server.js
```
