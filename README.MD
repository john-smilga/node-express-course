# Node and Express Course

Learn back-end JavaScript by building it: from the first Node script to an e-commerce API with login, roles, payments and email. Built with Node.js, Express, MongoDB and Mongoose.

This is the code for my [Node.js course](https://www.udemy.com/course/nodejs-tutorial-and-projects-course/?referralCode=E94792BEAE9ADD204BC7), and you can use it on its own.

## How to use this repo

Most projects have two folders:

- `starter`: the setup is ready, you write the API
- `final`: the finished version, to compare with yours

Every project is its own app, so install and start the one you want:

```bash
git clone https://github.com/john-smilga/node-express-course.git
cd node-express-course/03-task-manager/starter
npm install
npm start
```

Projects that use a database or an outside service need a `.env` file next to `app.js`. The table lists what goes in it. For `MONGO_URI` and `MONGO_URL`, a free MongoDB Atlas database works.

## Projects

| Project | What you build or learn | `.env` values |
|---|---|---|
| [Node Tutorial](./01-node-tutorial) | Modules, file system, streams, event loop, async patterns | none |
| [Express Tutorial](./02-express-tutorial) | Routes, middleware, HTTP methods | none |
| [Task Manager](./03-task-manager) | CRUD API with MongoDB and Mongoose | `MONGO_URI` |
| [Store API](./04-store-api) | Filtering, sorting and paging products | `MONGO_URI` |
| [JWT Basics](./05-JWT-Basics) | Signing and checking tokens | `JWT_SECRET` |
| [Jobs API](./06-jobs-api) | Users, login and private data | `MONGO_URI`, `JWT_SECRET`, `JWT_LIFETIME` |
| [Jobster API](./06.5-jobster-api) | The Jobs API connected to a React app | `MONGO_URI`, `JWT_SECRET`, `JWT_LIFETIME` |

### Course exclusive

These are explained only in the course. The code is here for everyone.

| Project | What you build or learn | `.env` values |
|---|---|---|
| [File Upload](./07-file-upload) | Local uploads and Cloudinary | `MONGO_URI`, `CLOUD_NAME`, `CLOUD_API_KEY`, `CLOUD_API_SECRET` |
| [Send Email](./08-send-email) | Nodemailer, Ethereal and SendGrid | `SENDGRID_API_KEY` |
| [Stripe Payment](./09-stripe-payment) | Taking a payment with Stripe | `STRIPE_KEY` |
| [E-Commerce API](./10-e-commerce-api) | Products, reviews, orders, roles | `MONGO_URL`, `JWT_SECRET`, `JWT_LIFETIME` |
| [Auth Workflow](./11-auth-workflow) | Email verification and password reset | `MONGO_URL`, `JWT_SECRET`, `JWT_LIFETIME` |

## Support

If the projects helped you, you can [buy me a coffee](https://www.buymeacoffee.com/johnsmilga) or star the repo.
