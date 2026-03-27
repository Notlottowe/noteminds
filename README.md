# Noteminds 🧠

Noteminds is an AI-powered personal developer notebook built with Next.js. It allows users to write down study notes and instantly clean, enhance, and format them using an integrated AI model, ensuring notes are organized and easy to read.

## ✨ Features

*   **AI Note Enhancement:** Powered by GPT-4o (via GitHub Models), the "Enhance" button cleans up grammar, improves flow, and formats raw notes without altering the core meaning.
*   **Minimalist UI:** A clean, distraction-free text editor tailored for developers and students.
*   **Dynamic Bottom Sheet:** A smooth, animated "More" menu for extended actions.
*   **Real-Time Clock:** Displays the user's current local time upon login.

## 🛠 Tech Stack

*   **Framework:** [Next.js](https://nextjs.org/) (App Router)
*   **Language:** TypeScript
*   **Styling:** Tailwind CSS
*   **AI Integration:** OpenAI SDK (configured for Azure/GitHub Models)
*   **Fonts:** Geist, Geist Mono, Rubik

## 🚀 Getting Started

### Prerequisites
You will need Node.js installed and a GitHub Models API token to run the AI enhancement feature.

### 1. Clone and Install
Clone the repository and install the dependencies:

\`\`\`bash
npm install
# or
yarn install
# or
pnpm install
\`\`\`

### 2. Environment Variables
Create a \`.env.local\` file in the root of your project and add your GitHub Models token:

\`\`\`env
GITHUB_MODELS_TOKEN=your_token_here
\`\`\`

### 3. Run the Development Server
Start the development server:

\`\`\`bash
npm run dev
# or
yarn dev
\`\`\`

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result. You can start editing the page by modifying \`app/page.tsx\`.

## 📂 Project Structure

*   \`app/page.tsx\`: The main user interface, containing the text editor and bottom sheet logic.
*   \`app/actions.ts\`: Server actions handling the OpenAI API calls for note enhancement.
*   \`app/layout.tsx\`: The root layout defining the HTML structure and global fonts.

## 🤝 Contributing
Feedback and contributions are welcome! Feel free to open an issue or submit a pull request.
