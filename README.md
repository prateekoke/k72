# React + Vite

A minimal, high-performance setup for building modern React applications with Vite, HMR (Hot Module Replacement), ESLint best practices, and **GSAP for advanced animations and smooth scrolling**.

## 📋 Overview

This template provides a streamlined development environment with all the essentials for building production-ready React applications. It leverages Vite's lightning-fast build tooling and module replacement, combined with GSAP for creating sophisticated animations and smooth scrolling experiences.

## ✨ Features

- **⚡ Lightning-Fast Development** - Powered by Vite's instant HMR
- **🎨 Modern React Setup** - React 18+ with optimized tooling
- **✨ Advanced Animations** - GSAP integration for smooth, performant animations
- **🎯 Smooth Scrolling** - Built-in scroll animations and transitions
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

## ✨ GSAP Integration

This project includes **GSAP (GreenSock Animation Platform)** for creating professional-grade animations and smooth scrolling effects.

### Installation

GSAP is included as a dependency. If you need to install it manually:

```bash
npm install gsap
```

### Basic Usage

#### Smooth Scroll

```javascript
import { gsap } from 'gsap';
import { ScrollToPlugin } from 'gsap/ScrollToPlugin';

gsap.registerPlugin(ScrollToPlugin);

// Smooth scroll to element
gsap.to(window, { duration: 1, scrollTo: '#target-element' });
```

#### Element Animations

```javascript
import gsap from 'gsap';

// Fade in animation
gsap.to('.element', { duration: 1, opacity: 1, ease: 'power2.out' });

// Scale and rotate animation
gsap.to('.box', { 
  duration: 1, 
  scale: 1.2, 
  rotation: 360,
  ease: 'back.out'
});
```

#### Timeline Animations

```javascript
import gsap from 'gsap';

const tl = gsap.timeline();

tl.to('.element1', { duration: 1, x: 100 })
  .to('.element2', { duration: 1, opacity: 1 }, 0.5)
  .to('.element3', { duration: 1, scale: 1.5 });
```

#### ScrollTrigger for Scroll-Based Animations

```javascript
import gsap from 'gsap';
import { ScrollTrigger } from 'gsap/ScrollTrigger';

gsap.registerPlugin(ScrollTrigger);

gsap.to('.element', {
  scrollTrigger: {
    trigger: '.element',
    start: 'top center',
    end: 'bottom center',
    scrub: 1, // smooth scrubbing
  },
  duration: 3,
  x: 500,
  rotation: 360
});
```

### Common Easing Functions

```javascript
// Power easing
ease: 'power1.inOut' // power1, power2, power3, power4
ease: 'back.out'
ease: 'elastic.out'
ease: 'bounce.out'
ease: 'circ.inOut'
```

### Resources

- [GSAP Official Documentation](https://gsap.com/docs)
- [GSAP Getting Started Guide](https://gsap.com/get-started)
- [ScrollTrigger Plugin](https://gsap.com/docs/v3/Plugins/ScrollTrigger)
- [GSAP Easing Visualizer](https://gsap.com/docs/v3/Eases)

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
- [GSAP Documentation](https://gsap.com/docs)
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
