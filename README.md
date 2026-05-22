# SparkNest - E2N36T1

![SparkNest Logo](https://via.placeholder.com/150x150?text=SparkNest)

[![Build Status](https://img.shields.io/travis/yourusername/sparknest/main.svg?style=flat-square)](https://travis-ci.org/yourusername/sparknest)
[![Code Climate](https://img.shields.io/codeclimate/github/yourusername/sparknest.svg?style=flat-square)](https://codeclimate.com/github/yourusername/sparknest)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](https://opensource.org/licenses/MIT)
[![Ruby Version](https://img.shields.io/badge/ruby-3.2.2-brightgreen.svg?style=flat-square)](https://www.ruby-lang.org/en/downloads/)
[![Rails Version](https://img.shields.io/badge/rails-7.1.3-blue.svg?style=flat-square)](https://rubyonrails.org/)

---

## 🚀 About the Project: Nurturing Ideas, Igniting Collaboration

Welcome to **SparkNest - E2N36T1**, your vibrant digital hub designed to connect creators, innovators, and dreamers from every walk of life. E2N36T1, standing for "Empowerment to Nurture 360-degree Talents, Version 1," represents our initial robust iteration towards building a truly encompassing platform where ideas (sparks) can be born, nurtured, and brought to fruition within a supportive community (nest).

In today's fast-paced world, finding the right people to collaborate with, receiving constructive feedback, and showcasing your unique talents can be a challenge. SparkNest aims to bridge this gap by providing an intuitive, feature-rich environment for:

*   **Discovering Inspiration:** Explore an endless stream of projects, skills, and portfolios from a diverse global community.
*   **Connecting with Peers:** Find like-minded individuals, potential collaborators, mentors, or even just friendly faces who share your passions.
*   **Showcasing Your Work:** Create stunning portfolios, detail your projects from conception to completion, and receive valuable insights.
*   **Collaborating Seamlessly:** Form teams, manage tasks, share files, and communicate effectively within a dedicated project workspace.
*   **Learning & Growing:** Share knowledge, ask questions, participate in discussions, and continually refine your craft.

Whether you're an aspiring artist looking for feedback, a developer seeking a co-founder for your next big idea, a writer searching for an editor, or a hobbyist wanting to share your latest creation, SparkNest provides the tools and community to help you succeed. We believe that every spark of an idea deserves the chance to grow into something remarkable, and every talent deserves a platform to shine.

This project is built with the robust and elegant Ruby on Rails framework, utilizing modern web technologies to deliver a fast, secure, and delightful user experience. We are committed to fostering an inclusive and positive community where creativity flourishes, and innovation thrives.

---

### ✨ Vision & Mission

**Vision:** To be the leading global platform where every creative spark finds its nest, fostering a world of collaborative innovation and empowered creators.

**Mission:** To provide an intuitive and powerful online ecosystem that enables individuals and teams to connect, collaborate, share knowledge, and bring their projects to life, supported by cutting-edge technology and a vibrant community.

---

### 🛠️ Technology Stack & Core Components

SparkNest - E2N36T1 leverages a modern and robust technology stack, ensuring scalability, maintainability, and a delightful user experience:

*   **Backend:**
    *   **Ruby on Rails (v7.1.3):** The cornerstone of our application, providing a solid MVC architecture, convention over configuration, and a rich ecosystem.
    *   **Ruby (v3.2.2):** The elegant and productive programming language powering Rails.
    *   **PostgreSQL:** Our primary relational database, chosen for its reliability, data integrity, and advanced features.
    *   **Redis:** Used for caching, real-time features, and background job queues.
    *   **Sidekiq:** Robust background job processor for handling asynchronous tasks (e.g., email notifications, image processing, data imports), ensuring a responsive user interface.
*   **Frontend:**
    *   **Hotwire (Stimulus & Turbo):** Our approach to building modern, fast, and dynamic web applications with minimal JavaScript, leveraging Rails' strengths for server-side rendering and efficient UI updates.
    *   **Tailwind CSS:** A utility-first CSS framework for rapidly building custom designs directly in your markup, ensuring a consistent and responsive user interface across all devices.
    *   **Action Text:** For rich text content editing, integrated seamlessly into Rails for articles, project descriptions, and comments.
    *   **Active Storage:** For handling file uploads (images, documents, videos) securely and efficiently, supporting various cloud storage services (local development, Amazon S3 for production).
*   **Authentication & Authorization:**
    *   **Devise:** A flexible authentication solution for user management (registration, login, password reset, etc.).
    *   **Pundit:** A simple and powerful authorization gem for managing user permissions based on policies.
*   **Testing:**
    *   **RSpec:** Comprehensive testing framework for robust unit, integration, and feature tests.
    *   **Capybara:** For simulating user interactions in browser-level integration tests.
    *   **FactoryBot:** For creating test data efficiently.
*   **Deployment & Operations:**
    *   **Git:** Version control system.
    *   **Docker / Docker Compose:** For consistent development environments and streamlined deployment.
    *   **Webpack (via jsbundling-rails):** For bundling JavaScript assets.
    *   **Sprockets (via cssbundling-rails):** For compiling CSS assets.

---

## 🌟 Key Features

SparkNest is packed with features designed to empower individuals and foster a thriving community:

### 👤 User & Profile Management
*   **Secure Authentication:** User registration, login, password recovery, and secure sessions powered by Devise.
*   **Customizable Profiles:** Users can create rich profiles showcasing their bio, skills, interests, social links, and portfolio projects.
*   **Avatar & Cover Photos:** Personalize profiles with custom avatars and stunning cover images.
*   **Skill Tagging:** Users can list and categorize their skills, making it easier for others to find collaborators with specific expertise.
*   **Activity Feed:** A personalized feed displaying updates from users and projects they follow.

### 🎨 Project & Portfolio Showcase
*   **Project Creation & Management:** Users can create detailed project pages, outlining their goals, progress, challenges, and outcomes.
*   **Rich Media Support:** Embed images, videos, and documents directly into project descriptions using Action Text and Active Storage.
*   **Categorization & Tagging:** Organize projects with relevant categories and tags for better discoverability.
*   **Milestone Tracking:** Break down projects into manageable milestones with completion statuses.
*   **Project Versions/Iterations:** Document the evolution of a project over time.
*   **Public/Private Projects:** Control the visibility of projects to the community or specific collaborators.

### 🤝 Collaboration & Community
*   **Team Formation:** Create project teams, invite members, and define roles within a project.
*   **Integrated Communication:** Dedicated project-specific chat channels for real-time collaboration among team members.
*   **Task Assignment & Tracking:** Assign tasks to team members with due dates and track progress collaboratively.
*   **File Sharing:** Share documents, design mockups, code snippets, and other project resources directly within the platform.
*   **Comments & Feedback:** Engage with projects and profiles through comments, likes, and constructive feedback.
*   **Direct Messaging:** Private messaging system for one-on-one communication between users.
*   **Following System:** Follow other users and projects to stay updated on their activities.
*   **Notifications:** Real-time and email notifications for important updates (new followers, comments, project invites, task assignments).

### 🔍 Discovery & Engagement
*   **Powerful Search:** Comprehensive search functionality to find users, projects, skills, and tags across the platform.
*   **Trending & Featured Content:** Discover popular and hand-picked projects and profiles.
*   **Personalized Recommendations:** Algorithmic suggestions for projects and users based on interests and activities.
*   **Category & Skill Browsing:** Explore content based on specific categories or skills.

### 📈 Administrative Features (for Admins)
*   **User Management:** View, edit, and moderate user accounts.
*   **Content Moderation:** Review and manage projects, comments, and other user-generated content to maintain community standards.
*   **Analytics Dashboard:** Basic insights into platform usage, popular content, and user engagement.

---

## ⚙️ Installation Guide

Follow these steps to get SparkNest - E2N36T1 up and running on your local machine for development.

### Prerequisites

Before you begin, ensure you have the following installed on your system:

*   **Git:** For cloning the repository.
    *   [Download Git](https://git-scm.com/downloads)
*   **Ruby (v3.2.2):** We recommend using a Ruby version manager like `rbenv` or `RVM`.
    *   [rbenv installation guide](https://github.com/rbenv/rbenv#installation)
    *   [RVM installation guide](https://rvm.io/rvm/install)
    *   Once installed, run: `rbenv install 3.2.2` or `rvm install 3.2.2` and set it as default.
*   **Bundler:** Ruby gem manager.
    *   `gem install bundler`
*   **PostgreSQL (v14+ recommended):** Our primary database.
    *   [Download PostgreSQL](https://www.postgresql.org/download/)
    *   Ensure it's running and you can connect to it. You might need to set up a superuser or a dedicated role for your application.
*   **Node.js (v18+ recommended):** For JavaScript runtime and asset compilation.
    *   [Download Node.js](https://nodejs.org/en/download/)
*   **Yarn (v1.x or v2+):** JavaScript package manager.
    *   `npm install --global yarn` (if you have npm)
    *   [Yarn installation guide](https://classic.yarnpkg.com/en/docs/install/)
*   **Redis:** For Sidekiq and caching.
    *   [Download Redis](https://redis.io/download/)
    *   Ensure it's running.

### Step-by-Step Local Setup

1.  **Clone the Repository:**
    ```bash
    git clone https://github.com/yourusername/sparknest.git
    cd sparknest
    ```

2.  **Install Ruby Dependencies:**
    ```bash
    bundle install
    ```
    This command reads the `Gemfile` and installs all the necessary Ruby gems.

3.  **Database Setup:**
    *   **Create Database User (Optional but Recommended):**
        If you haven't already, you might want to create a dedicated PostgreSQL user for your development environment.
        ```bash
        sudo -u postgres psql
        CREATE USER sparknest_dev WITH PASSWORD 'password';
        ALTER USER sparknest_dev WITH SUPERUSER; # For local convenience, though not recommended for production
        \q
        ```
        (Adjust `sparknest_dev` and `'password'` as needed).

    *   **Configure Database:**
        Copy the example database configuration file.
        ```bash
        cp config/database.yml.example config/database.yml
        ```
        Edit `config/database.yml` to match your local PostgreSQL setup (username, password, host). By default, Rails expects a user for your database. If you use the system default for postgres, you may not need to specify a password for `development`.

    *   **Create and Migrate Databases:**
        ```bash
        rails db:create
        rails db:migrate
        ```
        This creates the `sparknest_development` and `sparknest_test` databases and runs all pending migrations.

    *   **Seed Initial Data (Optional):**
        To populate your development database with some initial sample data (users, projects, etc.), run:
        ```bash
        rails db:seed
        ```
        This is highly recommended to explore the application without manually creating everything.

4.  **Install JavaScript Dependencies:**
    ```bash
    yarn install
    ```
    This command installs all packages listed in `package.json`.

5.  **Environment Variables:**
    SparkNest uses environment variables for sensitive data and configuration.
    ```bash
    cp .env.example .env
    ```
    Open the newly created `.env` file and configure necessary variables.
    *   `SECRET_KEY_BASE`: You can generate a new one with `rails secret`.
    *   `REDIS_URL`: Usually `redis://localhost:6379/0` for development.
    *   `MAILER_SENDER`: e.g., `no-reply@sparknest.com`
    *   `SMTP_USERNAME`, `SMTP_PASSWORD`, `SMTP_ADDRESS`, `SMTP_PORT`, `SMTP_DOMAIN`: for email sending in development (e.g., MailHog, Mailtrap, or a local SMTP server).

6.  **Verify Configuration and Run Tests (Recommended):**
    Ensure everything is set up correctly by running the test suite.
    ```bash
    bundle exec rspec
    ```
    All tests should pass. If not, troubleshoot any issues before proceeding.

7.  **Start Background Job Processor (Sidekiq):**
    In a separate terminal window, start the Sidekiq worker:
    ```bash
    bundle exec sidekiq
    ```
    Sidekiq is essential for handling asynchronous tasks like sending emails, processing image uploads, etc.

8.  **Start the Rails Server:**
    In your main terminal window, start the Rails application server:
    ```bash
    rails s
    ```

9.  **Access the Application:**
    Open your web browser and navigate to: `http://localhost:3000`

    You should now see the SparkNest application running!

---

### 🐳 Using Docker for Development (Optional)

For a more consistent and isolated development environment, you can use Docker.

1.  **Install Docker and Docker Compose:**
    *   [Docker Desktop](https://www.docker.com/products/docker-desktop) (includes Docker Compose)

2.  **Build Docker Images:**
    ```bash
    docker-compose build
    ```
    This will build the images for your web and database services.

3.  **Setup Database via Docker:**
    *   Run a one-off command to create and migrate the database:
        ```bash
        docker-compose run --rm web rails db:create db:migrate
        ```
    *   Seed initial data (optional):
        ```bash
        docker-compose run --rm web rails db:seed
        ```

4.  **Start the Services:**
    ```bash
    docker-compose up
    ```
    This will start the web server, database, Redis, and Sidekiq workers.

5.  **Access the Application:**
    Open your web browser and navigate to: `http://localhost:3000`

    (Note: If you're on Linux, you might need to adjust PostgreSQL permissions or use `sudo` with Docker commands depending on your setup.)

---

## 🤝 Contributing to SparkNest

We welcome and appreciate contributions from the community! Whether it's reporting a bug, suggesting a new feature, improving documentation, or submitting code, your help makes SparkNest better for everyone.

Please review the following guidelines before contributing.

### 📜 Code of Conduct

We are committed to fostering an open and welcoming environment. Please read and adhere to our [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) to ensure a positive experience for all contributors and users.

### 🐛 Reporting Bugs & Suggesting Features

*   **Bugs:** If you find a bug, please check the [Issues](https://github.com/yourusername/sparknest/issues) section first to see if it has already been reported. If not, open a new issue with a clear, concise title and a detailed description. Include steps to reproduce the bug, expected behavior, actual behavior, and your environment details (OS, browser, Ruby/Rails versions).
*   **Feature Requests:** We'd love to hear your ideas! Open a new issue in the [Issues](https://github.com/yourusername/sparknest/issues) section, clearly describe the feature, explain its use case, and how it would benefit the SparkNest community.

### 👨‍💻 Contributing Code

1.  **Fork the Repository:** Start by forking the `sparknest` repository on GitHub.
2.  **Clone Your Fork:** Clone your forked repository to your local machine.
    ```bash
    git clone https://github.com/your-username/sparknest.git
    cd sparknest
    ```
3.  **Create a New Branch:** Always work on a new branch for your feature or bug fix. Choose a descriptive name.
    ```bash
    git checkout -b feature/your-awesome-feature-name
    # OR
    git checkout -b bugfix/fix-for-issue-123
    ```
4.  **Set Up Your Development Environment:** Follow the [Installation Guide](#installation-guide) to get SparkNest running locally.
5.  **Make Your Changes:** Implement your feature or fix the bug.
    *   **Code Style:** Adhere to the existing code style. We use RuboCop for Ruby static code analysis. Run `bundle exec rubocop` to check for style violations.
    *   **Testing:** Write comprehensive tests for your changes.
        *   For new features, add unit, integration, and/or feature tests using RSpec.
        *   For bug fixes, add a regression test that fails without your fix and passes with it.
        *   Run the test suite frequently: `bundle exec rspec`
6.  **Commit Your Changes:** Write clear, concise, and descriptive commit messages. A good commit message explains *what* changed and *why*.
    ```bash
    git add .
    git commit -m "feat: Add user profile editing functionality"
    # OR
    git commit -m "fix: Resolve n+1 query issue on project index page"
    ```
7.  **Push to Your Fork:**
    ```bash
    git push origin feature/your-awesome-feature-name
    ```
8.  **Create a Pull Request (PR):**
    *   Go to your forked repository on GitHub and click "Compare & pull request" to open a new PR against the `main` branch of the `yourusername/sparknest` repository.
    *   Provide a detailed description of your changes, including:
        *   What problem does this PR solve?
        *   How does it solve it?
        *   Any relevant screenshots or GIFs for UI changes.
        *   Any potential side effects or considerations.
        *   Reference any related issues (e.g., `Closes #123`).
    *   Ensure all tests pass and that your code adheres to the Code of Conduct.
    *   Your PR will be reviewed by the maintainers. Be prepared to address feedback and make further changes if requested.

### 💡 Development Setup & Tools

*   **Linters:** We use `RuboCop` for Ruby and `ESLint` (if applicable) for JavaScript. Consider integrating them into your editor for real-time feedback.
*   **Pre-commit Hooks:** You might consider setting up Git pre-commit hooks (e.g., using `Overcommit` or `Husky`) to automatically run linters and tests before committing.

### 🙌 Recognition

We believe in recognizing every contribution. All contributors will be acknowledged in a `CONTRIBUTORS.md` file and/or the project's release notes.

Thank you for considering contributing to SparkNest! Your efforts help us build a better platform for everyone.

---

## 📄 License

SparkNest - E2N36T1 is open-source software released under the [MIT License](LICENSE.md).

---

## 📧 Contact

For any inquiries or support, please open an issue on the [Issues](https://github.com/yourusername/sparknest/issues) page or reach out to us at [support@sparknest.com](mailto:support@sparknest.com).

---

© 2023 SparkNest Team. All rights reserved.