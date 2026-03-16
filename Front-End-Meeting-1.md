# 📝 Meeting Notes

## 📗 General

| 📆 Date | 📍 Location | ⏰ Time |
|:---------:|:--------------:|:---------:|
| <March 16, 2026> |Google Meet | <Start – End> | 

---

## 👥 Participants
| Name                     | Status |
|--------------------------|:------:|
| Ebubekir Sıddık Erden    | ️✅     |
| Turgut Gürel             | ️✅     |
| İnan Kazancı             | ️✅     |
| Enes Öztürk              | ️✅     |

---

## 📋 Agenda

1. What is Typescript ? HTML, CSS, React ? Tailwind.css ? TanstackRouter ? ShadcnUI ?
2. Which files to touch, which files to not ?
3. Conventions about Typography, Component Creation, and colors

---

## 💬 Discussion Summary
```
Is it inside a shadcn component? (Card, Dialog, Sheet, etc.)
  └─ YES → Edit components/ui/<component>.tsx
  └─ NO  → Is it a heading or text in your own layout?
              └─ YES → Use <Display>, <Heading>, <Body>, <Muted> etc.
              └─ NO  → Is it a one-off style?
                          └─ YES → Add className directly (don't over-abstract)
```


## 🔗 Resources 
- **TanStackRouter video**: Very good video covering  almost everything this project needs for rooting
[link](https://www.youtube.com/watch?v=KcKkwF55Pes)
- **Tailwind Classes Documentation**: This is to be used extensively.
[link](https://tailwindcss.com/docs/styling-with-utility-classes)
- **ShadcnUI components**: This components are really nice and expected to be used constantly.
[link](https://ui.shadcn.com/docs/components)