# Vite React Server Plugin

A Vite plugin that enables React Server Components (RSC) streaming and static HTML page generation. It leverages experimental dependencies from React, specifically `react-server-dom-esm`.

## Installation

```sh
npm install -D vite-plugin-react-server
```

## Example Setup

### package.json Scripts

```json
"scripts": {
  "build": "build:static && build:client && build:server",
  "dev": "NODE_OPTIONS='--conditions react-server' vite",
  "start": "vite",
  "build:server": "NODE_OPTIONS='--conditions react-server' vite build",
  "build:client": "vite build --ssr",
  "build:static": "vite build"
}
```

### Sample Page Component

```tsx
// src/my-page.tsx
export const Page = ({ name }) => {
  return <div>Hello {name}</div>;
};
// src/async-page.tsx
export const Page = async ({ name }) => {
  return <div>Hello {name}</div>;
};
```

### Sample Props File

All of the below are valid

```ts
// src/my-props.ts
export const props = {
  name: "John Doe",
};
export const props = (url)=>{
  name: "John Doe",
};
export const props = async (url)=>{
  name: "John Doe",
}
// enum bonus
export const props = ['key']; // -> {key: "key"}
// Object.fromEntries()
export const props = [['key',{value: 'some value'}]]
```

## Contributions

If you want to help develop or maintain the plugin feel free to open a PR or issue on GitHub.
