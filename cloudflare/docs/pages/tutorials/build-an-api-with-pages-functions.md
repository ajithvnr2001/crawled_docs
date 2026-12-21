---
url: https://developers.cloudflare.com/pages/tutorials/build-an-api-with-pages-functions/
title: Build an API for your front end using Pages Functions \u00b7 Cloudflare Pages docs
method: scrapling+scrapegraph
fetched_at: 2026-12-21T08:35:48.561296+00:00
---

# Build an API for your front end using Pages Functions · Cloudflare Pages docs

> Source: https://developers.cloudflare.com/pages/tutorials/build-an-api-with-pages-functions/

  1. [Home](https://developers.cloudflare.com/)
  2. /[Pages](https://developers.cloudflare.com/pages/)
  3. /[Tutorials](https://developers.cloudflare.com/pages/tutorials/)
  4. /Build an API for your front end using Pages Functions



# Build an API for your front end using Pages Functions

Last updated Dec 21, 2026|Copy as Markdown|[View as Markdown](https://developers.cloudflare.com/index.md)|[Agent setup](https://developers.cloudflare.com/agent-setup/)

OverviewVideo Tutorial1\. Build your front end Create a new React project Set up your React project2\. Build your API Write your Pages Function3\. Deploy Deploy with Wrangler Deploy via the dashboardRelated resources

In this tutorial, you will build a full-stack Pages application. Your application will contain:

  * A front end, built using Cloudflare Pages and the [React framework](https://developers.cloudflare.com/pages/framework-guides/deploy-a-react-site/).
  * A JSON API, built with [Pages Functions](https://developers.cloudflare.com/pages/functions/get-started/), that returns blog posts that can be retrieved and rendered in your front end.



Note

Starting a new full-stack React project? You can build and deploy full-stack React applications directly on [Cloudflare Workers](https://developers.cloudflare.com/workers/framework-guides/web-apps/react/) with the Cloudflare Vite plugin.

## Video Tutorial

## 1\. Build your front end

To begin, create a new Pages application using the React framework.

### Create a new React project

In your terminal, create a new React project called `blog-frontend` using the `create-vite` command. Go into the newly created `blog-frontend` directory and start a local development server:

Create a new React applicationsh
    
    
    npx create-vite -t react blog-frontend
    cd blog-frontend
    npm install
    npm run dev

### Set up your React project

To set up your React project:

  1. Install [React Router ↗︎](https://reactrouter.com/start/declarative/installation) in the root of your `blog-frontend` directory:

npmyarnpnpmbun
         
         npm i react-router-dom@6
         
         yarn add react-router-dom@6
         
         pnpm add react-router-dom@6
         
         bun add react-router-dom@6

  2. Update `src/main.jsx` to wrap `<App />` in `<BrowserRouter>`:
         
         import { StrictMode } from "react";
         import { createRoot } from "react-dom/client";
         import { BrowserRouter } from "react-router-dom";
         import App from "./App.jsx";
         
         createRoot(document.getElementById("root")).render(
         	<StrictMode>
         		<BrowserRouter>
         			<App />
         		</BrowserRouter>
         	</StrictMode>,
         );

  3. Replace the contents of `src/App.jsx` with the following code to set up a router with two routes:
         
         import { Routes, Route } from "react-router-dom";
         
         import Posts from "./components/posts";
         import Post from "./components/post";
         
         function App() {
         	return (
         		<Routes>
         			<Route path="/" element={<Posts />} />
         			<Route path="/posts/:id" element={<Post />} />
         		</Routes>
         	);
         }
         
         export default App;

  4. In the `src` directory, create a new folder called `components`.

  5. In the `components` directory, create two files: `posts.jsx` and `post.jsx`. These files will load the blog posts from your API and render them.

  6. Populate `src/components/posts.jsx` with the following code:
         
         import { useEffect, useState } from "react";
         import { Link } from "react-router-dom";
         
         const Posts = () => {
         	const [posts, setPosts] = useState([]);
         
         	useEffect(() => {
         		const getPosts = async () => {
         			const resp = await fetch("/api/posts");
         			const postsResp = await resp.json();
         			setPosts(postsResp);
         		};
         
         		getPosts();
         	}, []);
         
         	return (
         		<div>
         			<h1>Posts</h1>
         			{posts.map((post) => (
         				<div key={post.id}>
         					<h2>
         						<Link to={`/posts/${post.id}`}>{post.title}</Link>
         					</h2>
         				</div>
         			))}
         		</div>
         	);
         };
         
         export default Posts;

  7. Populate `src/components/post.jsx` with the following code:
         
         import { useEffect, useState } from "react";
         import { Link, useParams } from "react-router-dom";
         
         const Post = () => {
         	const [post, setPost] = useState({});
         	const { id } = useParams();
         
         	useEffect(() => {
         		const getPost = async () => {
         			const resp = await fetch(`/api/post/${id}`);
         			const postResp = await resp.json();
         			setPost(postResp);
         		};
         
         		getPost();
         	}, [id]);
         
         	if (!Object.keys(post).length) return <div />;
         
         	return (
         		<div>
         			<h1>{post.title}</h1>
         			<p>{post.text}</p>
         			<p>
         				<em>Published {new Date(post.published_at).toLocaleString()}</em>
         			</p>
         			<p>
         				<Link to="/">Go back</Link>
         			</p>
         		</div>
         	);
         };
         
         export default Post;




## 2\. Build your API

You will now create a Pages Function that stores your blog content and retrieves it via a JSON API.

### Write your Pages Function

To create the Pages Function that acts as your JSON API:

  1. Create a `functions` directory in your `blog-frontend` directory.
  2. In `functions`, create a directory named `api`.
  3. In `api`, create a `posts.js` file.
  4. Populate `posts.js` with the following code:


    
    
    import posts from "./post/data";
    
    export function onRequestGet() {
    	return Response.json(posts);
    }

This code gets blog data (from `data.js`, which you will create in step 6) and returns it as a JSON response from the path `/api/posts`.

  5. In the `api` directory, create a directory named `post`.
  6. In the `post` directory, create a `data.js` file.
  7. Populate `data.js` with the following code. This is where your blog content, blog title, and other information about your blog live.


    
    
    const posts = [
    	{
    		id: 1,
    		title: "My first blog post",
    		text: "Hello world! This is my first blog post on my new Cloudflare Workers + Pages blog.",
    		published_at: new Date("2020-10-23"),
    	},
    	{
    		id: 2,
    		title: "Updating my blog",
    		text: "It's my second blog post! I'm still writing and publishing using Cloudflare Workers + Pages :)",
    		published_at: new Date("2020-10-26"),
    	},
    ];
    
    export default posts;

  8. In the `post` directory, create an `[[id]].js` file.
  9. Populate `[[id]].js` with the following code:

[[id]].jsjs
    
    
    import posts from "./data";
    
    export function onRequestGet(context) {
    	const id = context.params.id;
    
    	if (!id) {
    		return new Response("Not found", { status: 404 });
    	}
    
    	const post = posts.find((post) => post.id === Number(id));
    
    	if (!post) {
    		return new Response("Not found", { status: 404 });
    	}
    
    	return Response.json(post);
    }

`[[id]].js` is a [dynamic route](https://developers.cloudflare.com/pages/functions/routing/#dynamic-routes) used to accept a blog post `id`.

## 3\. Deploy

After you have configured your Pages application and Pages Function, deploy your project using Wrangler or via the dashboard.

### Deploy with Wrangler

In your `blog-frontend` directory, build your Vite application and run [`wrangler pages deploy`](https://developers.cloudflare.com/workers/wrangler/commands/pages/#pages-deploy) to deploy your project:
    
    
    npm run build
    npx wrangler pages deploy dist

### Deploy via the dashboard

To deploy via the Cloudflare dashboard, you will need to create a new Git repository for your Pages project and connect your Git repository to Cloudflare. This tutorial uses GitHub as its Git provider.

#### Create a new repository

Create a new GitHub repository by visiting [repo.new ↗︎](https://repo.new). After creating a new repository, prepare and push your local application to GitHub by running the following commands in your terminal:
    
    
    git init
    git remote add origin https://github.com/<YOUR-GH-USERNAME>/<REPOSITORY-NAME>
    git add .
    git commit -m "Initial commit"
    git branch -M main
    git push -u origin main

#### Deploy with Cloudflare Pages

Deploy your application to Pages:

  1. In the Cloudflare dashboard, go to the **Workers & Pages** page.

[ Go to **Workers & Pages** ↗ ](https://dash.cloudflare.com/?to=/:account/workers-and-pages)
  2. Select **Create application** (if prompted), select the link at the bottom of the page to continue to Cloudflare Pages (**Get started** or **Continue to Pages**), and select **Import an existing Git repository**.

  3. Select the new GitHub repository that you created and, in the **Set up builds and deployments** section, provide the following information:

Configuration option | Value  
---|---  
Production branch | `main`  
Build command | `npm run build`  
Build output directory | `dist`  
  



After configuring your site, begin your first deploy. You should see Cloudflare Pages installing your project dependencies and building your site.

By completing this tutorial, you have created a full-stack Pages application.

## Related resources

  * Learn about [Pages Functions routing](https://developers.cloudflare.com/pages/functions/routing/)



Was this helpful?

YesNo

[Edit page](https://github.com/cloudflare/cloudflare-docs/edit/production/src/content/docs/pages/tutorials/build-an-api-with-pages-functions.mdx)[Report issue](https://github.com/cloudflare/cloudflare-docs/issues/new/choose)
