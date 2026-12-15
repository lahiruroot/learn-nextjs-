# Next.js Beginner Coursework

**Coursework Title:** Build a Modern Student Management Web Application  
**Level:** Beginner  
**Duration:** 4–6 Weeks  
**Framework:** Next.js + TypeScript

> **Prerequisites:** Basic HTML, CSS, JavaScript, and React knowledge. See the [official Getting Started guide](https://nextjs.org/docs/app/getting-started) for details.  
> **Environment:** Node.js 20.9 or later ([installation requirements](https://nextjs.org/docs/app/getting-started/installation)).

## 1. Coursework Overview

**Objective:** Develop a functional Student Management System using Next.js, progressively applying frontend concepts, routing, data handling, and backend integration.

### Technologies

- [Next.js (App Router)](https://nextjs.org/docs/app)
- [TypeScript](https://nextjs.org/docs/app/api-reference/config/typescript)
- [Tailwind CSS](https://nextjs.org/docs/app/getting-started/css)
- [React](https://react.dev/learn)
- [Local Storage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage)
- JSON / Mock Data
- [Git & GitHub](https://docs.github.com/en/get-started/start-your-journey/hello-world)

### Recommended Learning Resources

| Resource | Link |
|---|---|
| Next.js official documentation | <https://nextjs.org/docs> |
| Next.js Learn (hands-on dashboard course) | <https://nextjs.org/learn> |
| React documentation | <https://react.dev/learn> |
| Tailwind CSS documentation | <https://tailwindcss.com/docs> |

---

## 2. Task List

> 📖 = official documentation for that task. Read the linked page **before** starting the task.

### Phase 01 — Fundamentals (Week 1)

- [ ] **Task 01:** Create a Next.js project using TypeScript.  
  📖 [Installation](https://nextjs.org/docs/app/getting-started/installation)
- [ ] **Task 02:** Understand the project directory structure.  
  📖 [Project Structure](https://nextjs.org/docs/app/getting-started/project-structure)
- [ ] **Task 03:** Understand `app`, `page.tsx`, and `layout.tsx`.  
  📖 [Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages) · [`page.js` reference](https://nextjs.org/docs/app/api-reference/file-conventions/page) · [`layout.js` reference](https://nextjs.org/docs/app/api-reference/file-conventions/layout)
- [ ] **Task 04:** Create reusable components.  
  📖 [React: Your First Component](https://react.dev/learn/your-first-component) · [Project Structure (organizing files)](https://nextjs.org/docs/app/getting-started/project-structure)
- [ ] **Task 05:** Understand props and component composition.  
  📖 [React: Passing Props to a Component](https://react.dev/learn/passing-props-to-a-component)
- [ ] **Task 06:** Apply Tailwind CSS styling.  
  📖 [CSS in Next.js (Tailwind CSS)](https://nextjs.org/docs/app/getting-started/css) · [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [ ] **Task 07:** Create a responsive navigation bar and footer.  
  📖 [Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages) · [Tailwind: Responsive Design](https://tailwindcss.com/docs/responsive-design)

**Deliverable:** Responsive university website with Home, About, and Contact pages.

### Phase 02 — Routing & Navigation (Week 2)

- [ ] **Task 08:** Create multiple routes using App Router.  
  📖 [Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages) · [Project Structure (routing files)](https://nextjs.org/docs/app/getting-started/project-structure)
- [ ] **Task 09:** Implement navigation using `Link`.  
  📖 [Linking and Navigating](https://nextjs.org/docs/app/getting-started/linking-and-navigating) · [`<Link>` component reference](https://nextjs.org/docs/app/api-reference/components/link)
- [ ] **Task 10:** Create nested routes.  
  📖 [Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)
- [ ] **Task 11:** Implement dynamic routes using `[id]`.  
  📖 [Dynamic Routes](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes)
- [ ] **Task 12:** Create a custom 404 page using `not-found.tsx`.  
  📖 [`not-found.js`](https://nextjs.org/docs/app/api-reference/file-conventions/not-found)
- [ ] **Task 13:** Implement loading states using `loading.tsx`.  
  📖 [`loading.js`](https://nextjs.org/docs/app/api-reference/file-conventions/loading)
- [ ] **Task 14:** Understand route groups.  
  📖 [Route Groups](https://nextjs.org/docs/app/api-reference/file-conventions/route-groups)

**Deliverable:** Multi-page student portal with dynamic student profile pages.

### Phase 03 — React & Client Interactions (Week 3)

- [ ] **Task 15:** Understand Server Components vs Client Components.  
  📖 [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [ ] **Task 16:** Implement `useState`.  
  📖 [React: `useState`](https://react.dev/reference/react/useState)
- [ ] **Task 17:** Implement `useEffect`.  
  📖 [React: `useEffect`](https://react.dev/reference/react/useEffect)
- [ ] **Task 18:** Create reusable form components.  
  📖 [Next.js Guide: Forms](https://nextjs.org/docs/app/guides/forms)
- [ ] **Task 19:** Implement form validation.  
  📖 [Next.js Guide: Forms (validation)](https://nextjs.org/docs/app/guides/forms)
- [ ] **Task 20:** Implement search and filtering.  
  📖 [Learn: Adding Search and Pagination](https://nextjs.org/learn/dashboard-app/adding-search-and-pagination) · [`useSearchParams`](https://nextjs.org/docs/app/api-reference/functions/use-search-params)
- [ ] **Task 21:** Implement sorting and pagination.  
  📖 [Learn: Adding Search and Pagination](https://nextjs.org/learn/dashboard-app/adding-search-and-pagination)

**Deliverable:** Interactive student dashboard.

### Phase 04 — Data Management (Week 4)

- [ ] **Task 22:** Create a mock student dataset.  
  📖 [Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data) *(use a local JSON/TypeScript file as your data source)*
- [ ] **Task 23:** Render data using map functions.  
  📖 [React: Rendering Lists](https://react.dev/learn/rendering-lists)
- [ ] **Task 24:** Implement CRUD operations.  
  📖 [Mutating Data](https://nextjs.org/docs/app/getting-started/mutating-data)
- [ ] **Task 25:** Store student information in Local Storage.  
  📖 [MDN: `localStorage`](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage) · [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components) *(Local Storage only works in Client Components)*
- [ ] **Task 26:** Implement create student functionality.  
  📖 [Mutating Data](https://nextjs.org/docs/app/getting-started/mutating-data)
- [ ] **Task 27:** Implement update student functionality.  
  📖 [Mutating Data](https://nextjs.org/docs/app/getting-started/mutating-data)
- [ ] **Task 28:** Implement delete student functionality.  
  📖 [Mutating Data](https://nextjs.org/docs/app/getting-started/mutating-data)

**Deliverable:** Student Management CRUD application.

### Phase 05 — Backend Integration (Week 5)

- [ ] **Task 29:** Understand Next.js Route Handlers.  
  📖 [Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers)
- [ ] **Task 30:** Create REST API endpoints.  
  📖 [Route Handlers](https://nextjs.org/docs/app/getting-started/route-handlers) · [`route.js` reference](https://nextjs.org/docs/app/api-reference/file-conventions/route)
- [ ] **Task 31:** Implement GET and POST requests.  
  📖 [`route.js` reference](https://nextjs.org/docs/app/api-reference/file-conventions/route)
- [ ] **Task 32:** Implement PUT/PATCH and DELETE requests.  
  📖 [`route.js` reference](https://nextjs.org/docs/app/api-reference/file-conventions/route)
- [ ] **Task 33:** Integrate a database (MongoDB or PostgreSQL).  
  📖 [Learn: Setting Up Your Database](https://nextjs.org/learn/dashboard-app/setting-up-your-database) · [MongoDB Docs](https://www.mongodb.com/docs/) · [PostgreSQL Docs](https://www.postgresql.org/docs/)
- [ ] **Task 34:** Implement server-side data fetching.  
  📖 [Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data)
- [ ] **Task 35:** Handle API errors and loading states.  
  📖 [Error Handling](https://nextjs.org/docs/app/getting-started/error-handling) · [`loading.js`](https://nextjs.org/docs/app/api-reference/file-conventions/loading)

**Deliverable:** Full-stack student management system.

### Phase 06 — Final Project (Week 6)

- [ ] **Task 36:** Design a professional dashboard.  
  📖 [Learn: Dashboard App Course](https://nextjs.org/learn/dashboard-app) · [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [ ] **Task 37:** Implement authentication.  
  📖 [Next.js Guide: Authentication](https://nextjs.org/docs/app/guides/authentication)
- [ ] **Task 38:** Create protected routes.  
  📖 [Next.js Guide: Authentication](https://nextjs.org/docs/app/guides/authentication) · [Proxy](https://nextjs.org/docs/app/getting-started/proxy)
- [ ] **Task 39:** Implement role-based access (Admin / Student).  
  📖 [Next.js Guide: Authentication (authorization)](https://nextjs.org/docs/app/guides/authentication)
- [ ] **Task 40:** Add responsive design.  
  📖 [Tailwind: Responsive Design](https://tailwindcss.com/docs/responsive-design)
- [ ] **Task 41:** Implement form and API error handling.  
  📖 [Error Handling](https://nextjs.org/docs/app/getting-started/error-handling) · [Next.js Guide: Forms](https://nextjs.org/docs/app/guides/forms)
- [ ] **Task 42:** Deploy the application to Vercel.  
  📖 [Deploying Next.js](https://nextjs.org/docs/app/getting-started/deploying) · [Vercel Docs](https://vercel.com/docs)
- [ ] **Task 43:** Create project documentation.  
  📖 [GitHub: About READMEs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
- [ ] **Task 44:** Upload source code to GitHub.  
  📖 [GitHub: Hello World](https://docs.github.com/en/get-started/start-your-journey/hello-world)

**Deliverable:** Deployed, authenticated, role-based student management system.

---

## 3. Final Project Requirements

Students should submit:

1. GitHub repository.
2. Live deployment URL.
3. README documentation.
4. Database schema.
5. Screenshots of the application.
6. Short project demonstration video.

## 4. Assessment Criteria

| Criteria | Marks |
|---|---:|
| Next.js fundamentals | 15 |
| Routing & navigation | 10 |
| UI / UX & responsive design | 15 |
| CRUD functionality | 20 |
| API & database integration | 15 |
| Authentication & security | 10 |
| Code quality & Git workflow | 5 |
| Documentation & presentation | 10 |
| **Total** | **100** |

---

## 5. Recommended Rules

- Use TypeScript throughout the project.
- Follow reusable component architecture.
- Use Git commits regularly.
- Avoid copying complete projects from tutorials.
- Explain the implementation during the final presentation.
- Students must be able to explain their own code.

---

## 6. Notes for Students

- Always check the documentation version. These links point to the current App Router docs (Next.js 16).
- Next.js does not document React hooks, Local Storage, databases, or Git, so those tasks link to React, MDN, database, and GitHub documentation instead.