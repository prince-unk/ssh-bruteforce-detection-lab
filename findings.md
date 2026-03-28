## 🧪 Case 1: Brute-Force Attack Detection

### Observation
A high number of failed login attempts (108) were observed from IP address `127.0.0.1`.

### Question
Does this indicate a successful brute-force attack?

### Action
Analyzed authentication logs and correlated login events with the activity timeline.

### Finding
- Multiple failed login attempts occurred in rapid succession
- All attempts originated from a single IP (localhost)
- Only one successful login was observed, which was manually performed during SSH verification

### Conclusion
The pattern confirms a brute-force attack simulation. However, no unauthorized access was achieved, as the only successful login was user-initiated.