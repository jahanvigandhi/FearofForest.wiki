---

# **Project Wiki: Version Control Strategy**

## **Why Git and GitHub?**  
For collaborative game development, **Git** and **GitHub** were chosen for:

### 1. **Distributed Workflow**  
   - Team members can work offline and commit changes locally. Critical for managing large assets (sprites, audio) without constant server reliance.

### 2. **Branching for Features**  
   - Example branches:  
     - `feature/attack-mechanic`: Isolate attack animations and logic.  
     - `bugfix/leaderboard-save`: Fix JSON serialization issues without disrupting the main game.  
   - Merging is seamless, ensuring stable builds.

### 3. **Community and Integrations**  
   - GitHub’s ecosystem supports:  
     - **GitHub Actions**: Automate testing for critical components (e.g., leaderboard saves).  
     - **Projects Tab**: Track tasks like "Implement Parallax Backgrounds" or "Balance Scoring System".  

---
