# 🎬 Examples

This page provides real-world examples of using **cin-dl**.

---

## 1. Download a video in best quality
```bash
cin-dl --url "https://cinemana/api/video/123"
````

By default, cin-dl downloads the highest available quality.

---

## 2. Save video with a custom filename

```bash
cin-dl --url "https://cinemana/api/video/123" --output mymovie.mp4
```

---

## 3. Save video to a specific folder

```bash
cin-dl --url "https://cinemana/api/video/123" --output ./downloads/mymovie.mp4
```

---

## 4. Fetch only metadata

```bash
cin-dl --url "https://cinemana/api/video/123" --info
```

This shows video information such as title, duration, and available qualities without downloading.

---

## 5. Download with a specific quality

```bash
cin-dl --url "https://cinemana/api/video/123" --quality 720p
```

---

## 6. Batch download (multiple videos)

Using a shell script or command chaining:

```bash
cin-dl --url "https://cinemana/api/video/101"
cin-dl --url "https://cinemana/api/video/102"
cin-dl --url "https://cinemana/api/video/103"
```

Or from a file:

```bash
cat urls.txt | xargs -n 1 cin-dl --url
```

---

✅ Next: Head over to [Development](Development) to learn how to work with the project as a contributor.
