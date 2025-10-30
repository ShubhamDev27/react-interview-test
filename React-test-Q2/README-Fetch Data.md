# Custom Hook for Fetching Data (useFetch)

A simple React project demonstrating how to create and use a custom hook `useFetch()` to fetch data from an API endpoint.

## Features
- Custom reusable hook for fetching data
- Handles loading and error states
- Easy to integrate with any API

## Prerequisites
- Node.js (v14+) and npm installed
- Basic knowledge of React hooks (`useState`, `useEffect`)

## Project Structure

vite-project/
├─ node_modules/
├─ public/
├─ src/
│  ├─ App.jsx
│  ├─ PostList.jsx
│  ├─ useFetch.jsx
│  └─ index.js
|  └─ index.css
|  └─ main.jsx
├─ package.json
└─ README.md
```

## Step-by-step: Run locally

1. **Create a new React app**
npx create-react-app vite-project
cd vite-project
```

2. **Create `useFetch.js` inside `src/`**
Paste this code:
```javascript
import { useState, useEffect } from "react";

function useFetch(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    if (!url) return;

    const fetchData = async () => {
      try {
        setLoading(true);
        const res = await fetch(url);
        if (!res.ok) throw new Error("Failed to fetch data");
        const json = await res.json();
        setData(json);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, [url]);

  return { data, loading, error };
}

export default useFetch;
```

3. **Create `PostList.js` inside `src/`**
```javascript
import React from "react";
import useFetch from "./useFetch";

function PostList() {
  const { data: posts, loading, error } = useFetch(
    "https://jsonplaceholder.typicode.com/posts"
  );

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error}</p>;

  return (
    <div>
      <h2>Post List</h2>
      <ul>
        {posts &&
          posts.map((post) => (
            <li key={post.id}>
              <strong>{post.title}</strong>
              <p>{post.body}</p>
            </li>
          ))}
      </ul>
    </div>
  );
}

export default PostList;
```

4. **Update `src/App.js`**
```javascript
import React from "react";
import PostList from "./PostList";

function App() {
  return (
    <div>
      <PostList />
    </div>
  );
}

export default App;
```

5. **Start the dev server**
```bash
npm install
npm start
```
Open `http://localhost:3000` in your browser.



