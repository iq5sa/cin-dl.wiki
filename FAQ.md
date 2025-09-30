# ❓ FAQ

Common questions about **cin-dl**.

---

## Q: Is cin-dl legal to use?
**A:** cin-dl is a technical tool. You are responsible for following copyright laws and the Terms of Service of any service you use.

---

## Q: Does cin-dl support playlists?
**A:** Not yet. Contributions are welcome via Feature Requests.

---

## Q: How do I report a bug?
**A:** Open an Issue using the [Bug Report template](../blob/main/.github/ISSUE_TEMPLATE/bug_report.md).  

Command to create a new branch for debugging:
```bash
~ » git checkout -b fix/bug-description
````

---

## Q: How do I request a feature?

**A:** Use the [[Feature Request template](https://chatgpt.com/blob/main/.github/ISSUE_TEMPLATE/feature_request.md)](../blob/main/.github/ISSUE_TEMPLATE/feature_request.md).

Example of creating a feature branch:

```bash
~ » git checkout -b feat/add-new-option
```

---

## Q: How do I update to the latest version?

**A:** Run the following commands:

```bash
~ » git pull origin main
~ » npm install
```

---

## Q: How can I see available CLI options?

**A:** Run:

```bash
~ » cin-dl --help
```

---

## Q: How do I test my changes locally?

**A:** Without installing globally:

```bash
~ » node ./bin/cin-dl.js --help
```

Or with global link:

```bash
~ » npm link
~ » cin-dl --help
```
