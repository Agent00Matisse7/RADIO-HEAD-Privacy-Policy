## RADIO-CREEP-Privacy-Policy

# 1. Data Collection and Usage
The Application is designed with a strong focus on user privacy and local data processing.

A. Personal Data
We do not collect, store, transmit, or share any personally identifiable information (PII). The Application does not require user accounts, names, email addresses, device identifiers, or any other information that could identify you.

B. Audio Data (Non-Personal)
Collection: The Application requires access to your device's microphone to capture audio data when the user explicitly presses the "Start Recording" button. This permission is requested from the operating system, and the user must grant it.

Usage: The audio data is used only for real-time signal processing and analysis (computing RMS energy, FFT, stability scores) entirely within your device's memory.

Storage: The raw audio data is temporarily saved to a temporary file directory on your device only for the duration of the analysis (when "Stop & Analyze" is pressed). It is deleted immediately after the analysis is complete.

No Transmission: The raw audio or the extracted signal processing data (Energy Profile, FFT magnitudes) are never transmitted off your device to any server, third party, or the Project owner.

# 2. Local Data Storage and Export
The Application allows the user to save the analysis results to a file, which is a user action, not a background collection process.

Exported Data: When the user selects "Save Plots as PDF" or "Save Plots as JPEG," the Application generates a file containing the non-identifiable analysis results (plots, stability score, prediction).

File Location: The user is prompted via the system's Document Picker to choose a location on their device ("On My iPhone," iCloud Drive, etc.). The Project owner has no access to this data or the location where you choose to save it.

# 3. Third-Party Services and Libraries
The Project relies on local device frameworks and mathematical libraries.

Swift/Apple Frameworks: The Project uses standard Apple frameworks, including SwiftUI, AVFoundation, and the Accelerate Framework. Your use of these frameworks is governed by Apple's own terms and policies.

No External Analytics: This Project does not integrate with any third-party analytics services (e.g., Google Analytics, Firebase, etc.) that track user behavior or crash reports.


# 4. Contact Information
If you have questions about this Privacy Policy or the Project's data handling practices, please open an Issue on the GitHub repository or contact the Project maintainer through the GitHub profile linked to the repository.

