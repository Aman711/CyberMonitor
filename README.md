# CyberMonitor
Architected a multi-threaded monitoring system that simulates real-world attack and defense scenarios for in-depth cybersecurity analysis. The tool captures behavioral patterns via advanced keystroke logging with timing analysis, clipboard monitoring, and encrypted screenshot captures.

## ⚠️ CRITICAL ETHICAL WARNING

**THIS TOOL IS FOR EDUCATIONAL PURPOSES ONLY!**

### ✅ LEGAL USES:
- Learning cybersecurity concepts
- Understanding malware behavior  
- Educational demonstrations
- Defensive security research
- Personal system monitoring (your own devices)

### ❌ ILLEGAL USES:
- Monitoring systems without permission
- Stealing credentials or personal data
- Corporate espionage
- Identity theft
- Any unauthorized surveillance

**By using this tool, you accept full responsibility for ethical and legal use.**

---

## 🎯 Project Overview

CyberMonitor is an advanced educational keylogger designed to demonstrate comprehensive cybersecurity concepts. This project showcases practical knowledge of:

- **System Monitoring**: Input capture, process tracking, system reconnaissance
- **Data Exfiltration**: Secure data transmission and storage techniques
- **Stealth Operations**: Anti-detection and persistence methods
- **Security Analysis**: Pattern recognition and threat assessment
- **Defensive Understanding**: How to detect and prevent such tools

---

## 🔥 Advanced Features

### Core Monitoring Capabilities
- **🎹 Keystroke Logging**: Advanced input capture with timing analysis
- **🖱️ Mouse Tracking**: Click and scroll event monitoring
- **📋 Clipboard Monitoring**: Real-time clipboard content capture
- **📸 Screenshot Capture**: Periodic screen monitoring
- **⚙️ Process Monitoring**: Real-time system process tracking

### Security & Analysis Features  
- **🔍 Pattern Recognition**: Detects potential sensitive data entry
- **📊 Typing Analysis**: Calculates WPM and typing patterns
- **🛡️ Data Encryption**: Secure storage of captured information
- **📈 Usage Analytics**: Application usage statistics
- **🔒 Integrity Verification**: Data authenticity checking

### Advanced Cybersecurity Concepts
- **📧 Data Exfiltration**: Email-based report transmission
- **👻 Stealth Techniques**: Anti-detection method demonstrations
- **🔄 Persistence Methods**: System startup integration concepts
- **🕵️ System Reconnaissance**: Comprehensive host profiling
- **📝 Comprehensive Logging**: Professional audit trail creation

---

## 🛠️ Installation & Setup

### Prerequisites
- Python 3.7 or higher
- Windows/macOS/Linux operating system
- Administrator/root privileges (for some features)

### Installation Steps

1. **Clone/Download Project**:
   ```bash
   # Download the project files to your local machine
   ```

2. **Install Dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Configure Settings** (Optional):
   Edit `monitor_config.json` to customize:
   ```json
   {
       "log_directory": "cyber_logs",
       "screenshot_interval": 300,
       "capture_screenshots": true,
       "monitor_clipboard": true,
       "stealth_mode": false
   }
   ```

4. **Run the Application**:
   ```bash
   python cybermonitor.py
   ```

---

## 🔧 Technical Architecture

### Threading Model
- **Main Thread**: Configuration and control
- **Keyboard Thread**: Input capture and analysis
- **Mouse Thread**: Mouse event monitoring
- **Screenshot Thread**: Periodic screen capture
- **Process Thread**: System monitoring
- **Report Thread**: Periodic analysis and reporting

### Security Features
- **Data Encryption**: AES-style encryption for stored data
- **Secure Transmission**: SMTP over TLS for email reports
- **Access Control**: File permissions and secure storage
- **Audit Logging**: Comprehensive activity tracking

---

## 🛡️ Detection & Prevention

### How to Detect This Tool
```python
# Detection methods (for defensive purposes):
1. Process monitoring - Look for Python processes with suspicious names
2. File system monitoring - Check for log directories and screenshot folders
3. Network monitoring - Monitor unusual email/network traffic
4. Resource usage - High CPU/memory usage from monitoring
5. Registry/startup analysis - Check for persistence mechanisms
```

### Prevention Techniques
- **Endpoint Detection**: Use EDR solutions to monitor system calls
- **Application Whitelisting**: Only allow approved executables
- **Behavioral Analysis**: Monitor for unusual typing/clicking patterns
- **Network Segmentation**: Limit data exfiltration capabilities
- **User Education**: Train users to recognize social engineering

---

## 📋 Configuration Options

### Basic Settings
```json
{
    "log_directory": "cyber_logs",
    "screenshot_interval": 300,
    "email_interval": 3600,
    "max_log_size": 10485760,
    "stealth_mode": false
}
```

### Monitoring Controls
```json
{
    "capture_screenshots": true,
    "monitor_clipboard": true,
    "monitor_processes": true,
    "keyboard_logging": true,
    "mouse_tracking": true
}
```

### Security Settings
```json
{
    "encrypt_data": true,
    "secure_deletion": true,
    "email_reports": false,
    "compress_logs": true
}
```
