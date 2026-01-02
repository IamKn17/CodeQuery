CodeQuery | Advanced Problem Search Engine

CodeQuery is a high-performance, client-side search application designed for competitive programmers. It allows users to navigate a massive dataset of over 14,000 problems from LeetCode and Codeforces with sub-millisecond search latency.

🚀 Key Features

1. Advanced TF-IDF Search Engine

Unlike standard keyword matching, CodeQuery implements a Term Frequency-Inverse Document Frequency (TF-IDF) algorithm.

Mathematical Ranking: Ranks problems based on keyword importance rather than simple presence.

Cosine Similarity: Uses vector dot-products to determine a "Match %" for every result.

Synonym Normalization: Automatically maps terms like "dynamic programming" to "dp" to ensure consistent results.

2. High-Performance Indexing

Handling 14,000+ entries in a browser can typically cause UI freezing. CodeQuery solves this via:

Asynchronous Chunking: The engine builds the search index in background chunks of 800 problems.

Non-Blocking UI: Maintains a smooth 60fps experience while the "brain" of the app is warming up.

3. Local Progress Tracking

No backend? No problem. CodeQuery uses browser localStorage to turn a search tool into a personal training log:

Solved Toggle: Problems are automatically marked as solved when clicked.

Persistence: Your progress stays saved even after closing the browser.

Smart Filters: Toggle "Hide Solved" to find new challenges or "Only Solved" to review your history.

Mastery Tracker: A visual progress bar in the sidebar tracks your total solved count against personal goals.

4. Faceted Filtering

Refine your search across multiple dimensions:

Platform: Filter by LeetCode or Codeforces.

Difficulty: Unified grading system covering LeetCode tiers (Easy/Med/Hard) and Codeforces ratings (800–2500+).

Topics: Multi-select tags for specific algorithms like DP, Greedy, Graphs, and Math.

🛠️ Technical Stack

Frontend: HTML5, Tailwind CSS

Search Logic: Vanilla JavaScript (Vector Space Modeling)

Data Format: JSON-based metadata storage

📖 How it Works (The Math)

The search engine treats every problem as a vector in a multi-dimensional space. When you type a query:

Query Vectorization: Your search terms are converted into a mathematical weight.

Scoring: The app calculates the angle between your query vector and all 14,000 problem vectors.

Ranking: The problems with the smallest "angle" (highest Cosine Similarity) are bubbled to the top.

⚙️ Setup & Usage

Scrape Data: Run your Python scraper to generate the problems.json file.

Environment: Place index.html and problems.json in the same directory.

Launch: Open index.html in any modern web browser.

Search: Wait for the "Engine Ready" indicator and start typing.

💡 Optimization Note

The application uses Chunked Rendering. Even if a search query matches 10,000 problems, the DOM only renders 50 results at a time. This keeps the memory footprint low and the scrolling performance high.
