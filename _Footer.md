<html>
<body>
<!--StartFragment--><html><head></head><body><h1>CHAPTER 4 – CONCEPT GENERATION</h1><p>Concept generation is the process of developing different possible solutions for the proposed <strong>Mechatronics Attendance Punching Machine</strong>. The functions of the machine are studied and different components and technologies are considered to generate alternative designs.</p><p>The main aim is to develop a machine that is <strong>accurate, reliable, low-cost, easy to operate, compact, and suitable for educational institutions, offices, and industries</strong>.</p><hr><h1>4.1 ESTABLISHING FUNCTIONS</h1><p>The main functions of the attendance punching machine are divided into input, processing, storage, output, communication, and mechanical functions.</p><h3>Main Functions</h3>
Function | Purpose | Possible Solution
-- | -- | --
User Identification | Identify the person | RFID / Fingerprint
Data Input | Receive user information | RFID reader / Fingerprint sensor / Keypad
Processing | Verify the user | Arduino / ESP32
Time Measurement | Obtain current date and time | RTC module
Attendance Decision | Accept or reject punch | Microcontroller
Data Storage | Save attendance | SD card / EEPROM
User Feedback | Inform the user | LCD / OLED
Audio Indication | Confirm successful punch | Buzzer
Visual Indication | Show system status | LEDs
Communication | Transfer attendance data | USB / Wi-Fi / Bluetooth
Power Supply | Supply required voltage | Adapter / Battery
Mechanical Protection | Protect components | Enclosure

<hr><h1>SELECTED CONCEPT</h1><p>After comparing the four concepts, <strong>Design 3 – RFID + Fingerprint Hybrid Attendance System</strong> is selected as the most suitable concept for the proposed mechatronics project.</p><h3>Reason for Selection</h3><p>The hybrid design provides:</p><ul><li><p>Reliable identification</p></li><li><p>Better protection against proxy attendance</p></li><li><p>Automatic date and time recording</p></li><li><p>Local data storage</p></li><li><p>Visual and audio feedback</p></li><li><p>Possibility of Wi-Fi communication</p></li><li><p>Good combination of mechanical, electrical, electronics, and software elements</p></li></ul><p>Therefore, <strong>Design 3 provides a good balance between functionality, reliability, security, cost, and project complexity.</strong></p><h1>FINAL CONCEPT FLOW</h1><pre><code class="language-text">        USER
          │
          ▼
 ┌───────────────────┐
 │ RFID / FINGERPRINT│
 └─────────┬─────────┘
           ▼
 ┌───────────────────┐
 │      ESP32        │
 │   Verification    │
 └─────────┬─────────┘
           │
           ▼
 ┌───────────────────┐
 │    RTC MODULE     │
 │   Date + Time      │
 └─────────┬─────────┘
           ▼
 ┌───────────────────┐
 │ Attendance Check  │
 └─────────┬─────────┘
           ▼
 ┌───────────────────┐
 │   SD CARD STORAGE │
 └─────────┬─────────┘
           │
      ┌────┴─────┐
      ▼          ▼
    DISPLAY   BUZZER/LED
      │
      ▼
   Wi-Fi DATA
   (Optional)
</code></pre><p><strong>Concept generation conclusion:</strong> The morphological chart helped generate multiple possible solutions by combining different technologies for identification, control, storage, display, communication, and power. Four concepts were developed and compared, with the <strong>RFID + fingerprint hybrid system</strong> selected as the preferred design.</p></body></html><!--EndFragment-->
</body>
</html>