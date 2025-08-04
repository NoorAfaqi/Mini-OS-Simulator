# Mini OS Simulator

A C-based operating system simulator that demonstrates fundamental OS concepts including process management, memory allocation, scheduling, and resource management through an interactive terminal-based interface.

## 🚀 Features

### Core OS Concepts
- **Process Management**: Multi-threading with pthreads and process scheduling
- **Memory Management**: Dynamic RAM allocation and tracking
- **Resource Management**: HDD space allocation and monitoring
- **Process Scheduling**: Ready queue implementation with circular buffer
- **Boot System**: Login authentication and system initialization

### Applications & Utilities
The simulator includes 10 built-in applications, each with specific memory requirements:

| Application | Memory Usage | Description |
|-------------|-------------|-------------|
| Calculator | 20MB | Mathematical calculations (`gnome-calculator`) |
| Clock | 15MB | Time and alarm management (`gnome-clocks`) |
| Media Player | 100MB | Audio/video playback (`vlc`) |
| Camera | 50MB | Camera controls (`cameractrls`) |
| Browser | 80MB | Web browsing (`firefox`) |
| File Explorer | 40MB | File system operations |
| Calendar | 10MB | Date and calendar view (`cal`) |
| Task Manager | 50MB | System monitoring (`gnome-system-monitor`) |
| Notepad | 60MB | Text editing (`gnome-text-editor`) |
| Games | 300MB | Collection of 4 games |

### File System Operations
The File Explorer provides comprehensive file management:
- Open files
- Copy files
- Move/cut files
- Create directories
- List files and directories
- Delete files and directories

### Games Collection
- Chess
- Mahjongg
- Mines
- Nibbles

## 🛠️ System Requirements

- **Operating System**: Linux (Ubuntu/Debian recommended)
- **Desktop Environment**: GNOME (for application compatibility)
- **Dependencies**:
  - GCC compiler with pthread support
  - GNOME applications (calculator, clocks, text-editor, system-monitor)
  - VLC media player
  - Firefox browser
  - Camera controls utility

## 📦 Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/yourusername/Mini-OS-Simulator.git
   cd Mini-OS-Simulator
   ```

2. **Install dependencies**:
   ```bash
   sudo apt update
   sudo apt install build-essential gnome-calculator gnome-clocks gnome-text-editor gnome-system-monitor vlc firefox cameractrls
   ```

3. **Compile the project**:
   ```bash
   cd app
   gcc -o os os.c -lpthread
   gcc -o games games.c -lpthread
   gcc -o fileExp fileExp.c -lpthread
   ```

4. **Make shell scripts executable**:
   ```bash
   chmod +x *.sh
   ```

## 🎮 Usage

### Starting the OS Simulator
```bash
cd app
./os
```

### Login Information
- **Username**: Noor
- **Password**: 123

### Navigation
1. **Boot Process**: The system will prompt for RAM and HDD allocation
2. **Main Menu**: Choose from 10 available applications
3. **Application Launch**: Applications open in separate terminal windows
4. **Memory Management**: System tracks available RAM and prevents over-allocation
5. **Exit**: Select any option other than 1-11 to shut down

### File Explorer Usage
- Navigate through file operations menu
- Each operation opens in a separate terminal window
- Follow on-screen prompts for file/directory operations

### Games
- Select "Games" from main menu
- Choose from 4 available games
- Each game opens in a separate terminal window

## 🏗️ Architecture

### Data Structures
```c
struct process {
    int p1;
};

struct ReadyQueue {
    struct process queue[10];
    int front;
    int rear;
};
```

### Key Components
- **Process Management**: Uses `fork()` and `execvp()` for application launching
- **Threading**: pthread-based concurrent execution
- **Synchronization**: Semaphore-based resource locking
- **Memory Tracking**: Global RAM allocation monitoring
- **Queue Management**: Circular buffer for process scheduling

### Process Flow
1. **Boot**: Resource allocation and authentication
2. **Menu**: User selection and application queuing
3. **Scheduling**: Ready queue processes applications
4. **Execution**: Memory-checked application launching
5. **Cleanup**: Resource deallocation on termination

## 🔧 Technical Details

### Memory Requirements
- **Total Applications**: ~725MB (if all running simultaneously)
- **Minimum RAM**: 100MB recommended
- **HDD Space**: Configurable during boot

### Process Scheduling
- **Algorithm**: First-Come-First-Served (FCFS)
- **Queue Size**: 10 processes maximum
- **Memory Check**: Prevents over-allocation

### Error Handling
- Memory insufficiency handling
- Process termination cleanup
- Invalid input validation

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly on Linux/GNOME environment
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Noor Afaqi** - 2025

## 📝 Notes

This is an educational project designed to demonstrate operating system concepts through practical implementation. It's intended for learning purposes and may require modifications for production use.

---

**Note**: This simulator requires a Linux environment with GNOME desktop and specific applications installed. It's designed for educational purposes to understand OS concepts like process management, memory allocation, and scheduling algorithms.

