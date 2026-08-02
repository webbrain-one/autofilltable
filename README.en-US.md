# SmartFill.AI - Smart Resume Auto-Fill Tool

[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen)](https://zyxcambridge.github.io/autofilltable/)

[View Project Website](https://zyxcambridge.github.io/autofilltable/)

> Note: If the page shows a 404 error, please make sure GitHub Pages is set to use the gh-pages branch.
<!-- Add a default password he  Email one level, can also be modified  ：Xuexi_2025 -->
## Introduction
This tool leverages LLM (Large Language Model) technology to intelligently identify form fields and automatically fill in personal resume information. It supports quickly filling in information in any application via the right-click menu, improving job-seeking efficiency.

## Core Features
- Quickly fill resume information in any application via the right-click menu
- Intelligently identify form field types (name, email, work experience, etc.)
- Automatically generate appropriate content based on context
- Supports multiple resume fields (basic information, education background, work experience, skills, etc.)
- Processes personal information locally to protect privacy and security

Based on your requirements and the existing technical plan, below is a complete design plan for implementing right-click auto-fill of personal resume information on Mac systems using LLM (Large Language Models):

---

### 1. Technical Architecture Design
1. **System-Level Integration**
   - Use **Swift + Automator** to develop a system-level right-click menu extension, registering `com.apple.services` to implement global right-click menu support.
   - Use **AppleScript** or **JavaScript for Automation** to monitor the user's selected text area and capture the content of the input field where the cursor is located.

2. **LLM Model Deployment**
   - **Locally Fine-Tuned Model**: Based on open-source ChatGLM-6B or LLaMA architecture, fine-tune using resume datasets (such as job descriptions and personal information fields) to enable precise identification of fields like "email" and "phone".
   - **Context Understanding**: Refer to the context fusion technology from webpage [3], combining current text content with the user's personal information database to generate fill suggestions (e.g., auto-completing an email after detecting "Contact" followed by a blank).

3. **Data Security Plan**
   - Personal information storage uses an **SQLCipher** encrypted database, with keys managed through the Mac system Keychain.
   - The transmission process uses **HTTPS+SSL Pinning** to prevent man-in-the-middle attacks (applicable in cloud sync scenarios).

---

### 2. Core Feature Implementation
1. **Right-Click Trigger Logic**
   ```swift
   // Register right-click menu service
   NSSharingService(named: .compose)?.perform(withItems: [selectedText])
   // Call LLM inference interface
   let result = LLMEngine.predict(context: selectedText, userData: keychainData)
   ```
   *（Refer to the plugin invocation logic from webpage [8]）*

2. **Field Identification and Filling**
   - **LLM Input**: `Current text fragment + User personal information JSON`
   - **Output Example**:
     ```json
     {"action": "insert", "position": 15, "content": "yonghu@example.com"}
     ```
   - Implement content insertion at the cursor position via **NSTextInputClient**.

3. **Personalized Configuration**
   - Users can manage multiple identity profiles (e.g., job-seeking version, social version) in the settings interface, referring to the modular design from webpage [4].
   - Supports custom fill rules, for example: "When 'Emergency Contact' is detected, prioritize filling in the parent's phone number."

---

### 3. Development Toolchain
| Module          | Technology Selection                 | Reference Source       |
|---------------|--------------------------|---------------|
| Frontend Interaction      | SwiftUI + AppKit         | Webpages [6][8]    |
| Model Training      | LLaMA-Factory fine-tuning framework    | Webpage [2]       |
| Data Encryption      | SQLCipher + AES-256-GCM  | Webpage [11]      |
| Automation Script    | JXA (JavaScript for Automation) | Webpage [6] |

---

### 4. Advanced Optimization Directions
1. **Cross-Application Adaptation**
   - Write input adapters specifically for Safari/Chrome browsers, Pages/Word documents, etc., to solve the DOM structure differences across different applications.

2. **Intelligent Error Correction**
   - Integrate an intelligent error correction feature similar to webpage [4], which automatically prompts corrections when the LLM detects an incorrectly formatted email.

3. **Voice Input Extension**
   - Refer to the speech-to-text technology from webpage [3] to support voice command triggers for filling (e.g., "Fill in work email").

---

### 5. Testing and Deployment
1. **Unit Test Cases**
   ```python
   # Test email detection accuracy
   def test_email_detection():
       input_text = "联系方式："
       expected = "yonghu@example.com"
       assert llm_predict(input_text) == expected
   ```
   *（Refer to the testing method from webpage [2]）*

2. **Distribution Plan**
   - Provide one-click installation via **Homebrew**:
     `brew install --cask resume-autofill`
   - To list on the Mac App Store, sandboxing must be enabled to restrict file access permissions.

---

This plan comprehensively leverages LLM's intelligent recognition, system-level integration, and security protection. Compared to traditional fill tools (such as the POI-TL template filling from webpage [5]), it offers context awareness, and compared to online resume platforms (like webpage [4]), it places greater emphasis on local privacy protection. The development cycle is estimated at 2-3 months; initially, basic field filling can be implemented, with intelligent recommendation features iterated in later stages.

## Dependencies
- Python 3.x
- rumps (macOS status bar application)
- pyobjc-framework-Quartz (access macOS Accessibility APIs)
- openai (integrate OpenAI API)
- keyring (securely store credentials)
- cryptography (data encryption)

## Installation
1. Install Python 3.x
2. Install required libraries
    ```sh
    pip install rumps pyobjc-framework-Quartz pyobjc-core openai requests cryptography keyring tk Pillow
    ```
3. Run the installation script to install the right-click menu service
    ```sh
    ./install_service.sh
    ```

## Usage
1. Select text in any application (e.g., form field labels)
   - Supported field types: email, phone, name, address, education experience, work experience, skills, project experience, personal profile
   - Supports both Chinese and English keywords (e.g., "邮箱" or "Email")
2. Right-click and select "Services > SmartFill Resume Info"
3. The system will automatically analyze the field type and fill in the corresponding resume information
4. The information will be automatically inserted at the cursor position

## Notes
- System Accessibility permissions may need to be granted on first use
- Make sure complete resume information is filled in the profile
- If you need to use the OpenAI API, please configure the API key in the settings

## Update Profile
Personal profile data is stored in the `profiles/default.json` file. You can directly edit this file to update your personal information. The file structure is as follows:

```json
{
  "version": "1.0",
  "data": {
    "basic": {
      "name": "Name",
      "gender": "Gender",
      "birth_year": "Birth Year",
      "email": "Email",
      "phone": "Phone",
      "location": "Location"
    },
    "education": [
      {
        "period": "Time Period",
        "school": "School Name",
        "degree": "Degree",
        "major": "Major"
      }
    ],
    "work_experience": [
      {
        "company": "Company Name",
        "period": "Time Period",
        "title": "Position",
        "highlights": [
          "Work Highlight 1",
          "Work Highlight 2"
        ]
      }
    ],
    "skills": {
      "ai_frameworks": ["Skill 1", "Skill 2"],
      "hardware": ["Hardware Skills"],
      "certifications": ["Certifications"],
      "achievements": ["Achievements"]
    }
  }
}
```

## Contributing
Feel free to open issues and submit improvement suggestions. You can contribute code by submitting a Pull Request.

## License
This project is licensed under the MIT License. See the LICENSE file for details.
