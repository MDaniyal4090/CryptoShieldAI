# 07. Frontend (React and Plotly)

## Structure
```text
frontend/src/
├── App           tabs and layout
├── api           all calls to the backend
├── components/   chart, card, table
└── pages/
    ├── Dashboard
    ├── Transactions
    ├── Upload
    └── ModelInfo
```

## Steps
1. Create a React project with Vite (JavaScript).
2. Install the Plotly library.
3. Forward `/api` requests to the backend port in the Vite settings.
4. Build the tab layout.
5. Build the pages one by one.
6. Add loading, empty and error messages everywhere.
7. Check the layout on a small screen.

## Pages
| Page | Content |
|------|---------|
| Dashboard | Total, High, Review and Low cards; risk level bar chart; alerts by time step |
| Transactions | Filters, paged table, detail panel, review form, PDF button |
| Upload | File picker, result table, error message |
| Model | Precision, recall, F1, PR-AUC comparison |

## Design tips
- Use one colour per risk level and always show the level name too.
- Show the data split in details, because scores on training rows look better than they are.
- Keep it clean: one font, few colours, clear headings.

## Done when
- [ ] All pages show real data
- [ ] A review saves and a PDF downloads
