# 🎬 AI Movie Insight Builder

AI Movie Insight Builder is a web application that allows users to enter an IMDb Movie ID and get detailed information about the movie including poster, cast, ratings, and plot summary.
The application also provides an AI-generated summary of audience sentiment based on available data.

---

# 🚀 Live Demo

Deployed on Vercel

Example:
https://ai-movie-insight-builder.vercel.app

---

# 📌 Features

* Search movie using **IMDb Movie ID**
* Fetch movie details from **OMDb API**
* Display movie poster
* Show cast list
* Show release year and rating
* Display plot summary
* AI-based audience sentiment summary
* Sentiment classification:

  * Positive
  * Mixed
  * Negative
* Responsive UI (Mobile + Desktop)

---

# 🛠 Tech Stack

Frontend

* React
* TypeScript
* Vite
* Tailwind CSS

API

* OMDb API (Movie data)

Deployment

* Vercel

---

# 📂 Project Structure

```
ai-movie-insight-builder
│
├── src
│   ├── components
│   ├── pages
│   ├── services
│   ├── hooks
│   └── types
│
├── public
├── package.json
├── vite.config.ts
└── README.md
```

---

# ⚙️ Setup Instructions

### 1️⃣ Clone the repository

```
git clone https://github.com/yourusername/ai-movie-insight-builder.git
```

### 2️⃣ Navigate into project folder

```
cd ai-movie-insight-builder
```

### 3️⃣ Install dependencies

```
npm install
```

### 4️⃣ Add OMDb API key

Create `.env` file in project root

```
VITE_OMDB_API_KEY=your_api_key_here
```

Get API key from
http://www.omdbapi.com/apikey.aspx

---

### 5️⃣ Run the project

```
npm run dev
```

App will run at

```
http://localhost:5173
```

---

# 🔍 Example API Request

```
https://www.omdbapi.com/?i=tt0133093&apikey=YOUR_API_KEY
```

Example Movie ID

```
tt0133093
```

(Movie: The Matrix)

---

# 📡 API Integration

Movie data is fetched from **OMDb API**

Example fields used:

* Title
* Poster
* Actors
* Plot
* Year
* IMDB Rating

---

# 🧠 AI Sentiment Insight

The application generates an AI summary of audience sentiment based on available review data.

Sentiment categories:

* Positive
* Mixed
* Negative

---

# 📱 Responsive Design

The UI is fully responsive and works on:

* Desktop
* Tablet
* Mobile devices

---

# 🚀 Deployment

The project is deployed using **Vercel**

Deployment Steps:

1. Push project to GitHub
2. Import repository in Vercel
3. Configure build settings
4. Deploy

---

# ⚠️ Assumptions

* IMDb ID is required for searching movies
* OMDb API provides reliable movie data
* AI summary is generated based on available information

---

# 👨‍💻 Author

Satyajit Langote
Full Stack Developer

---

# 📄 License

This project is created for internship assignment evaluation purposes.
