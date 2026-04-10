# 🧮 Finance Smart – AI Financial Advisor

Finan Smart is an **AI-powered financial advice platform** built with the **latest Next.js**.  
It helps users manage their **income, expenses, and budgets** while receiving **personalized AI-driven financial recommendations**.  

This project integrates modern full-stack tools like **Clerk, Drizzle, Neon, and OpenAI** to deliver a secure, scalable, and intelligent financial dashboard.  

---

## 🚀 Features
- 🔐 **Authentication & User Management** with Clerk  
- 📊 **Interactive Dashboard** for income, expenses, and budgets  
- 🤖 **AI-Powered Financial Insights** via OpenAI API  
- 🗄️ **Database Integration** with Drizzle ORM + Neon (Postgres)  
- 🎨 **Modern UI** with Shadcn, TailwindCSS & Aceternity UI  
- 📱 **Responsive Design** for desktop & mobile  
- ⚡ Built with **TypeScript** for type safety and scalability  

---

## 🛠️ Tech Stack
- **Frontend:** Next.js, React, TypeScript  
- **UI/Styling:** TailwindCSS, Shadcn/UI, Aceternity UI, Tabler Icons  
- **Auth:** Clerk  
- **Database:** Neon (Postgres) with Drizzle ORM  
- **AI:** OpenAI API  
- **Other:** Preline, Vercel (deployment)  

---

## 📂 Project Structure
finan-smart/
│── src/
│ ├── app/ # Next.js app router
│ ├── components/ # UI components
│ ├── lib/ # Utils & helpers
│ ├── db/ # Drizzle ORM & DB config
│ └── styles/ # Tailwind & global styles
│── drizzle/ # Migrations
│── public/ # Assets
│── .env.local # API keys & env variables
│── package.json
│── README.md

yaml
Copy code

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the repo
```bash
git clone https://github.com/YOUR_USERNAME/finan-smart.git
cd finan-smart
2️⃣ Install dependencies
bash
Copy code
npm install
# or
yarn install
3️⃣ Setup environment variables
Create a .env.local file in the root directory and add:

env
Copy code
NEXT_PUBLIC_CLERK_FRONTEND_API=<your-clerk-frontend-api>
CLERK_SECRET_KEY=<your-clerk-secret-key>

DATABASE_URL=<your-neon-database-url>

OPENAI_API_KEY=<your-openai-api-key>
4️⃣ Run database migrations
bash
Copy code
npm run db:push
5️⃣ Start the development server
bash
Copy code
npm run dev
Your app will be live at http://localhost:3000 🎉

📖 Usage
Sign up / Login using Clerk

Add your income, expenses, and budgets

The dashboard displays visual insights

AI generates personalized financial advice based on your data

📸 Screenshots
Add screenshots of your dashboard & AI response here.

🤝 Contributing
Pull requests are welcome! For major changes, please open an issue first to discuss what you’d like to change.

📜 License
This project is licensed under the MIT License – feel free to use and modify.

💡 Credits
Developed by [Your Name] ✨

Inspired by Mends Albert / Tube Guruji tutorials
