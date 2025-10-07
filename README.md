# School Management System (EfetGroup)

A desktop application built with Electron, Vite, React, TypeScript, and SASS for managing school operations. This system connects to an Oracle database to manage teachers, students, parents, events, and exams.

## ✨ Features

- **User Management**: Manage Teachers, Students, and Parents
- **School Events Management**: Create and track school events
- **Exam Scheduling**: Schedule and manage exams
- **Dashboard with Statistics**: Real-time overview of school data
- **Modern UI**: Glassmorphism design with particle background effects
- **Responsive Design**: Works seamlessly across different screen sizes

## 🚀 Technologies Used

- **Frontend**: React 18 + TypeScript
- **Desktop**: Electron
- **Build Tool**: Vite
- **Styling**: SASS with modern CSS animations
- **Database**: Oracle DB
- **UI Components**: FontAwesome icons, React Calendar
- **Animations**: React Spring, Custom CSS animations

## 🛫 Quick Start

```sh
# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build
```

## 📂 Project Structure

```tree
├── electron/                    # Electron main process
├── src/
│   ├── components/             # React components
│   │   ├── Sidebar/           # Navigation sidebar
│   │   ├── PageContent/       # Main content area
│   │   ├── ParticleBackground/ # Animated background
│   │   ├── UserAdd/           # User management
│   │   ├── SchoolEvent/       # Event management
│   │   └── Meals/             # Meal management
│   ├── database/              # Oracle DB connection
│   └── assets/                # Images and static files
├── build/                     # App icons
└── public/                    # Static assets
```

## 🎨 UI Features

- **Particle Animation Background**: Dynamic floating particles with connecting lines
- **Glassmorphism Design**: Modern glass-effect UI components
- **Smooth Animations**: Hover effects, transitions, and micro-interactions
- **Responsive Layout**: Adapts to different screen sizes
- **Modern Typography**: Clean, readable fonts with proper hierarchy

## 🔧 Additional Features

- **Auto-updater**: Built-in electron-updater support
- **E2E Testing**: Playwright test configuration
- **TypeScript**: Full type safety
- **Hot Reload**: Fast development with Vite HMR

## 📋 Requirements

- Node.js >= 14.18.0 || >=16.0.0
- Oracle Database (for data persistence)
- Windows/macOS/Linux support

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request
