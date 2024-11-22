LOGO

1. [What Is Signify?](https://github.com/EIP-TEK89/trio-signo-fullstack/wiki#what)
2. [What Is Signify For?](https://github.com/EIP-TEK89/trio-signo-fullstack/wiki#purpose)
3. [What Problem Does Signify Solve?](https://github.com/EIP-TEK89/trio-signo-fullstack/wiki#problem)
4. [What Design Principles Underlie Signify?](https://github.com/EIP-TEK89/trio-signo-fullstack/wiki#principles)
5. [How Does Signify Accomplish Its Goals?](https://github.com/EIP-TEK89/trio-signo-fullstack/wiki#how)

# What Is Signify?  
**Signify** is an innovative platform designed for learning French Sign Language (LSF). Its mission is to make this learning process accessible, interactive, and engaging for a wide audience, including individuals with hearing impairments, their caregivers, and anyone curious about learning a new language. By leveraging gamification and artificial intelligence (AI), Signify ensures an enjoyable, user-friendly experience for all learners.


# What Is Signify For?  
Signify is tailored to:  
- Enhance communication for deaf or hearing-impaired individuals.  
- Empower caregivers and professionals to better support their patients or loved ones by learning LSF.  
- Encourage personal growth and cultural exploration for those interested in learning a new language out of curiosity or passion.  

The platform also fosters community interaction, helping users practice and refine their skills in a supportive environment.

# What Problem Does Signify Solve?  
Signify addresses several challenges:  
1. **Accessibility Barrier**: Many resources for learning LSF are expensive or hard to find.  
2. **Lack of Engagement**: Traditional methods of learning sign language can be monotonous and discouraging.  
3. **Limited Support**: Caregivers and families often struggle to access tools that make learning LSF straightforward.  

Signify overcomes these issues with a gamified, free-to-access (freemium) model, ensuring inclusivity and sustained motivation.

# What Design Principles Underlie Signify?  
The key design principles driving Signify are:  
- **Inclusivity**: Ensuring that people from all backgrounds and skill levels can use the platform.  
- **Engagement**: Using gamification, leaderboards, and streak systems to keep users motivated.  
- **Innovation**: Leveraging AI for real-time recognition of signs and personalized learning paths.  
- **Accessibility**: Providing a multi-platform experience (web and mobile) optimized for different user needs.  
- **Community-Oriented Design**: Fostering interaction among users to create a vibrant, supportive learning ecosystem.

---

# How Does Signify Accomplish Its Goals?  
Signify achieves its objectives through:  
1. **AI-Powered Recognition**: Using advanced machine learning (via PyTorch) to recognize and provide feedback on user-performed signs.  
2. **Gamified Learning**: Incorporating levels, scores, and rewards to make learning fun and interactive.  
3. **Tailored Experiences**: Offering personalized reminders and progress tracking.  
4. **Multi-Platform Access**: Enabling seamless use across devices, ensuring flexibility for all users.  
5. **Free and Freemium Model**: Making the core learning experience free while offering advanced features through a premium subscription.  

These components collectively create a dynamic, enjoyable, and effective learning platform for all users. 

# 👐 Signify - Fullstack

**Signify** is an interactive platform dedicated to learning French Sign Language (LSF). This project is based on a modern fullstack architecture to offer a smooth, immersive, and accessible user experience. The interactive front-end is supported by a robust back-end and powerful artificial intelligence for real-time sign recognition.

## 🌟 Key Features

- **AI Sign Recognition**: Real-time feedback via the user's camera.
- **Gamification**: Level, points, and leaderboard system to motivate regular practice.
- **Multi-platform Accessibility**: Usable on mobile and web.
- **Personalized Progress**: Reminders and notifications to encourage daily practice.

## 🖥️ Technologies Used

### Front-End

- ![TypeScript](https://img.shields.io/badge/TypeScript-%23007ACC.svg?style=for-the-badge&logo=typescript&logoColor=white)
- ![React](https://img.shields.io/badge/React-%2361DAFB.svg?style=for-the-badge&logo=react&logoColor=black)
- ![Vite](https://img.shields.io/badge/Vite-%23646CFF.svg?style=for-the-badge&logo=vite&logoColor=white)
- ![HTML5](https://img.shields.io/badge/HTML5-%23E34F26.svg?style=for-the-badge&logo=html5&logoColor=white)
- ![CSS3](https://img.shields.io/badge/CSS3-%231572B6.svg?style=for-the-badge&logo=css3&logoColor=white)

### Back-End

- ![NestJS](https://img.shields.io/badge/NestJS-%23E0234E.svg?style=for-the-badge&logo=nestjs&logoColor=white)
- ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-%23336791.svg?style=for-the-badge&logo=postgresql&logoColor=white)
- ![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=Prisma&logoColor=white)

### Artificial Intelligence

- ![PyTorch](https://img.shields.io/badge/PyTorch-%23EE4C2C.svg?style=for-the-badge&logo=pytorch&logoColor=white)
- ![Python](https://img.shields.io/badge/Python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)

## ⚙️ Prerequisites

- **Node.js** v14 or higher
- **npm** or **yarn**
- **PostgreSQL** for database management

## 🚀 Installation

### 1. Clone the repository

```bash
git clone https://github.com/EIP-TEK89/trio-signo-fullstack.git
cd trio-signo-fullstack
```

### 2. Install dependencies

#### Front-End

```bash
cd trio-signo-front
npm install
```

#### Back-End

```bash
cd trio-signo-back
npm install
```

### 3. Configure the database

Configure PostgreSQL with a specific user and database.

Create a `.env` file in the backend folder with the following information:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/signify
```

### 4. Start the project

```bash
sudo docker compose build
sudo docker compose up
```

The front-end will be available at `http://localhost:3000`.  
The back-end server will be available at `http://localhost:4000`.  

## 🧪 Running Tests

#### Front-End

```bash
cd trio-signo-front
npm test
```

#### Back-End

```bash
cd trio-signo-back
npm test
```

## 🚢 Deployment

To be documented.

## 👥 Contributing

The steps for contributing to the project are described in the wiki [CONTRIBUTING](Contributing).
