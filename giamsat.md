# Giám sát

```
[ Logs / Events ]
        ↓
      SIEM
 (Detect + Alert)
        ↓
      SOAR
 (Automate Response)
        ↓
   Action / Incident
```

| Tiêu chí           | SIEM | SOAR |
| ------------------ | ---- | ---- |
| Thu thập log       | ✅   | ❌   |
| Correlation        | ✅   | ❌   |
| Phát hiện tấn công | ✅   | ❌   |
| Tự động phản ứng   | ❌   | ✅   |
| Playbook           | ❌   | ✅   |
| Quản lý incident   | ⚠️   | ✅   |
