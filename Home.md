# Getting Started

### Prerequisites
Before you begin, ensure you have met the following requirements:
- Node.js version 18.17.0 or above

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/homayunmmdy/admin.git
   ```
   
2. **Navigate to the project directory:**
   ```bash
   cd nexca
   ```

3. **Install the dependencies:**
   ```bash
   npm install
   ```

### Configuration

1. **Copy the sample environment file and rename it:**
   ```bash
   cp .env.sample .env.local
   ```

2. **Create your own `.env` file and customize the configuration as needed:**
   - Open the `.env.local` file and edit the values according to your setup.
   - Ensure all necessary environment variables are configured.

### Running the Project

1. **Start the development server:**
   ```bash
   npm run dev
   ```

2. **Access the admin panel:**
   - Open your browser and go to `http://localhost:3000` (or the port number specified in your `.env` file).
   - Enjoy the admin panel

# Hosting on Vercel (Recommended)

Vercel is an excellent choice for hosting your Node.js applications, especially for projects with frontend frameworks like Next.js. Here's how you can host your project on Vercel:

1. **Sign Up/Log In to Vercel:**
   - Go to [Vercel's website](https://vercel.com/) and sign up for an account if you don't have one.
   - Log in to your Vercel account.

2. **Connect Your Git Repository:**
   - Click on the "New Project" button.
   - Vercel will prompt you to import a Git repository. Select the repository you cloned earlier (`admin`).
   - Follow the prompts to connect your Git repository to Vercel.

3. **Configure Environment Variables:**
   - During the setup process, Vercel will ask you to configure environment variables.
   - Enter the same environment variables you configured in your `.env.local` file.
   - Make sure they match exactly to avoid deployment issues.

4. **Deploy the Project:**
   - Once everything is set up, click "Deploy".
   - Vercel will build and deploy your application automatically.

5. **Access Your Deployed Application:**
   - After the deployment is complete, Vercel will provide you with a live URL.
   - You can access your admin panel using this URL.

With Vercel, you also get features like automatic CI/CD, custom domains, and easy environment management, making it a convenient and powerful platform for hosting your application.