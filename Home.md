# React Social Media App Documentation

Welcome to the official documentation for the React Social Media App! This wiki serves as a comprehensive guide to understand and contribute to the project.

## Table of Contents

1. [Overview](#overview)
2. [Getting Started](#getting-started)
   - [Installation](#installation)
   - [Running the App](#running-the-app)
3. [Components](#components)
   - [CreatePost](#createpost)
   - [PostListProvider](#postlistprovider)
   - [PostList](#postlist)
   - [Post](#post)
4. [Contributing](#contributing)
   - [How to Contribute](#how-to-contribute)
   - [Code Style](#code-style)
   - [Testing](#testing)
5. [Security](#security)
   - [Security Policy](#security-policy)
   - [Reporting Security Issues](#reporting-security-issues)
6. [License](#license)

---

## 1. Overview <a name="overview"></a>

The React Social Media App is a frontend application built with React.js, designed for creating, viewing, and managing user-generated posts. It leverages React's component-based architecture and context API for state management.

---

## 2. Getting Started <a name="getting-started"></a>

### Installation <a name="installation"></a>

To install and run the React Social Media App locally, follow these steps:

1. Clone the repository:
   ```bash
   git clone https://github.com/rishibharadwajsai/social-media-app.git
   cd social-media-app
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

### Running the App <a name="running-the-app"></a>

To start the development server:
   ```bash
   npm run dev
   ```

Open your browser and navigate to `http://localhost:5173` to view the app.

---

## 3. Components <a name="components"></a>

### CreatePost <a name="createpost"></a>

The `CreatePost` component allows users to create new posts by filling out a form with fields for user ID, post title, content, number of views, and tags. Upon submission, it sends a POST request to add the post to the backend.

### PostListProvider <a name="postlistprovider"></a>

The `PostListProvider` component manages the state of `postList`, which stores all posts fetched from the backend. It uses `useReducer` to handle actions for adding, deleting, and initializing posts.

### PostList <a name="postlist"></a>

The `PostList` component renders a list of posts fetched from the `PostListProvider` context. It includes a loading indicator while posts are being fetched and displays a welcome message when no posts are available.

### Post <a name="post"></a>

The `Post` component renders an individual post with its title, content, tags, and number of views. It provides a delete button (`MdDelete` icon) to delete the post.

---

## 4. Contributing <a name="contributing"></a>

We welcome contributions to the React Social Media App! Here's how you can contribute:

### How to Contribute <a name="how-to-contribute"></a>

1. Fork the repository and create a new branch for your changes.
2. Make your changes, ensuring they follow the project's coding style and conventions.
3. Test your changes thoroughly and commit them with clear messages.
4. Push your branch to your fork and submit a pull request to the `main` branch.

### Code Style <a name="code-style"></a>

- Follow consistent coding style as demonstrated in the existing codebase.
- Use meaningful variable and function names and comment your code when necessary.

### Testing <a name="testing"></a>

- Ensure your changes are thoroughly tested, including both new features and bug fixes.
- Run existing tests to ensure they pass before submitting a pull request.

---

## 5. Security <a name="security"></a>

### Security Policy <a name="security-policy"></a>

Our security policy outlines how to report security vulnerabilities and our commitment to addressing them promptly.

### Reporting Security Issues <a name="reporting-security-issues"></a>

To report a security issue, please email us directly at [rishi.lella123@gmail.com](mailto:rishi.lella123@gmail.com). Provide detailed information about the vulnerability and steps to reproduce it.

---

## 6. License <a name="license"></a>

This project is licensed under the MIT License. See the [LICENSE](./LICENSE) file for more details.
