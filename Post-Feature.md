# 🚀 How to Add the Post Feature from Nexca to Your Project

Follow this step-by-step guide to integrate the Post feature from Nexca into your Next.js project. 🛠️

## 1️⃣ Preparation

Before getting started, make sure you have your Next.js project running. If you're unsure how to do this, check the official [Next.js documentation](https://nextjs.org/docs/getting-started/installation). This guide is written for **TypeScript** and **Next.js Page Router**. Support for App Router and vanilla JavaScript will be added in the future. 

This feature involves **5 steps**: 

- Handler
- Model
- API
- Cache (optional)
- Necessary Hooks & Post Form

## 2️⃣ Handler

1. Open your project and create a new file called **RequestHandler.ts** in your utility folder.
2. Add the following code to manage requests:

```javascript
import { NextResponse } from "next/server";

class RequestHandler {
  //@ts-ignore
  constructor(Model, Cache) {
    //@ts-ignore
    this.Model = Model;
    //@ts-ignore
    this.Cache = Cache;
  }

  async GetAll() {
    try {
      if (process.env.NEXT_PUBLIC_STATUS == "dev") {
        //@ts-ignore
        return NextResponse.json({ data: this.Cache }, { status: 200 });
      } else {
        //@ts-ignore
        const data = await this.Model.find();
        return NextResponse.json({ data }, { status: 200 });
      }
    } catch (error) {
      console.error(error);
      return this.ErrorResponse(error);
    }
  }

  //@ts-ignore
  async Post(req, successMessage) {
    try {
      const body = await req.json();
      const formData = body.formData;
      //@ts-ignore
      await this.Model.create(formData);
      return NextResponse.json(
        { message: successMessage || "Data created successfully" },
        { status: 201 }
      );
    } catch (error) {
      console.error(error);
      return this.ErrorResponse(error);
    }
  }

  //@ts-ignore
  async Get(id) {
    try {
      if (process.env.NEXT_PUBLIC_STATUS === "dev") {
        //@ts-ignore
        const document = this.Cache.find((doc) => doc._id === id);
        if (document) {
          return NextResponse.json({ document }, { status: 200 });
        }
      } else {
        //@ts-ignore
        const document = await this.Model.findOne({ _id: id });
        if (!document) {
          return NextResponse.json({ message: "Not Found" }, { status: 404 });
        }
        return NextResponse.json({ document }, { status: 200 });
      }
    } catch (error) {
      console.error(error);
      return this.ErrorResponse(error);
    }
  }

  //@ts-ignore
  async DELETE(id, successMessage) {
    try {
      //@ts-ignore
      const deleteDocument = await this.Model.findByIdAndDelete(id);
      if (!deleteDocument) {
        return NextResponse.json({ message: "Not Found" }, { status: 404 });
      }
      return NextResponse.json(
        { message: successMessage || "Data deleted successfully" },
        { status: 200 }
      );
    } catch (error) {
      console.error(error);
      return this.ErrorResponse(error);
    }
  }

  //@ts-ignore
  ErrorResponse(err) {
    return NextResponse.json({ message: "Error", err }, { status: 500 });
  }
}

export default RequestHandler;
```

## 3️⃣ Model

1. Create a new folder named `models` to store your models.
2. Add a file for your **Post model**:

```javascript
import mongoose, { Schema } from "mongoose";
//@ts-ignore
mongoose.connect(process.env.MONGODB_URI);
mongoose.Promise = global.Promise;

const postSchema = new Schema(
  {
    title: String,
    imgurl: String,
    description: String,
    body: String,
  },
  {
    timestamps: true,
  }
);

const Post = mongoose.models.Post || mongoose.model("Post", postSchema);

export default Post;
```

## 4️⃣ API

1. Create a new API route: **`/api/posts`**.
2. Inside, create your `route.ts` file and use the handler, model, and cache:

```javascript 
import RequestHandler from "@/util/handler/RequestHandler";

export async function GET() {
  const handler = new RequestHandler(PostModel, PostsCache);
  return handler.GetAll();
}

//@ts-ignore
export async function POST(req) {
  const handler = new RequestHandler(PostModel, PostsCache);
  return handler.Post(req, "Post created successfully 🎉");
}
```

3. Create another folder called `[id]` to handle single post operations. Inside this folder, create the following `route.ts` file:

```javascript
import { NextResponse } from "next/server";

//@ts-ignore
export async function GET(req, { params }) {
  const { id } = params;
  const handler = new RequestHandler(PostModel, PostsCache);
  return handler.Get(id);
}

//@ts-ignore
export async function PUT(req, { params }) {
  try {
    const { id } = params;

    const body = await req.json();
    const ticketData = body.formData;

    const updateTicketData = await PostModel.findByIdAndUpdate(id, {
      ...ticketData,
    });

    return NextResponse.json(
      { message: "Post updated successfully ✨" },
      { status: 200 }
    );
  } catch (error) {
    console.error(error);
    return NextResponse.json({ message: "Error", error }, { status: 500 });
  }
}

//@ts-ignore
export async function DELETE(req, { params }) {
  const { id } = params;
  const handler = new RequestHandler(PostModel, PostsCache);
  return handler.DELETE(id, "Post deleted successfully 🗑️");
}
```

## 5️⃣ Cache (Optional) 💾

This optional part speeds up the development process by reading data from a cache file instead of the database when `NEXT_PUBLIC_STATUS` is set to `dev`. Note that in dev mode, **POST**, **UPDATE**, and **DELETE** operations will not work, as data is read from the cache.

```javascript 
import { PostsCacheType } from "@/types/entities";

const PostsCache: PostsCacheType[] = [
  // Your cached data here
];

export default PostsCache;
```

---

Now you're ready to add the Post feature to your project! 🎉🚀