# React + Vite

A minimal, high-performance setup for building modern React applications with Vite, HMR (Hot Module Replacement), and ESLint best practices.

## 📋 Overview

This template provides a streamlined development environment with all the essentials for building production-ready React applications. It leverages Vite's lightning-fast build tooling and module resolution to deliver an exceptional developer experience.

## ✨ Features

- **⚡ Lightning-Fast Development** - Powered by Vite's instant HMR
- **🎨 Modern React Setup** - React 18+ with optimized tooling
- **🔍 Code Quality** - Pre-configured ESLint with best practices
- **🚀 Optimized Builds** - Fast, optimized production builds
- **📦 Minimal Dependencies** - Keep your project lean and maintainable

## 🚀 Getting Started

### Prerequisites
- Node.js 16.0 or higher
- npm or yarn package manager

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd K72

# Install dependencies
npm install
# or
yarn install
```

### Development Server

```bash
npm run dev
# or
yarn dev
```

The application will be available at `http://localhost:5173`

### Production Build

```bash
npm run build
# or
yarn build
```

### Preview Production Build

```bash
npm run preview
# or
yarn preview
```

## 📦 Official Plugins

### React Plugin Options

We provide support for two official Vite React plugins:

#### [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react)
- Uses **Babel** for Fast Refresh
- Best for maximum compatibility and customization
- Ideal for projects requiring advanced Babel transformations

```bash
npm install @vitejs/plugin-react
```

#### [@vitejs/plugin-react-swc](https://github.com/vitejs/plugin-react-swc)
- Uses **SWC** (Speedy Web Compiler) for Fast Refresh
- Superior performance for large codebases
- Recommended for projects prioritizing build speed

```bash
npm install @vitejs/plugin-react-swc
```

## 🔧 Configuration

### Vite Configuration

See `vite.config.js` for plugin and build configuration options.

### React Compiler

The React Compiler is not enabled by default in this template. To enable optimizations:

- **Learn More:** [React Compiler Installation Guide](https://react.dev/learn/react-compiler/installation)
- Provides automatic memoization and dependency optimization
- Recommended for performance-critical applications

## 📝 ESLint Configuration

This template includes a basic ESLint setup. For production applications, we recommend:

### Enhanced Type-Safe Linting

Extend the configuration with TypeScript type-aware rules:

```bash
npm install --save-dev @typescript-eslint/eslint-plugin @typescript-eslint/parser
```

**Recommended Resources:**
- [TypeScript ESLint Template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts)
- [TypeScript ESLint Documentation](https://typescript-eslint.io/)

### ESLint Rules

Update `.eslintrc.cjs` to include type-aware rules:

```javascript
module.exports = {
  extends: [
    'eslint:recommended',
    'plugin:@typescript-eslint/recommended-type-checked'
  ],
  // ... additional configuration
}
```

## 📂 Project Structure

```
K72/
├── src/
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css
├── public/
├── vite.config.js
├── eslintrc.cjs
├── package.json
└── README.md
```

## 🛠️ Available Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start development server with HMR |
| `npm run build` | Build for production |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint on source files |

## 📚 Learning Resources

- [Vite Documentation](https://vitejs.dev/)
- [React Documentation](https://react.dev/)
- [Babel Documentation](https://babeljs.io/)
- [SWC Documentation](https://swc.rs/)
- [ESLint Documentation](https://eslint.org/)

## 🤝 Contributing

Contributions are welcome! Please follow the established code style and ESLint rules.

## 📄 License

This template is part of the Vite project and follows the same license.

## 🆘 Support

For issues and questions:
- Check the [Vite Discussions](https://github.com/vitejs/vite/discussions)
- Review [GitHub Issues](https://github.com/vitejs/vite/issues)
- Consult the official documentation

---

**Happy coding!** 🚀
