# ডিজিটাল হাজিরা ও বেতন (Offline)

গার্মেন্টস শ্রমিকের হাজিরা, ওভারটাইম, বেতন, পে-স্লিপ, অগ্রিম/লোন ও প্রোডাকশন হিসাবের অফলাইন অ্যাপ। সার্ভার বা ইন্টারনেট লাগে না; ডাটা ব্রাউজারে (localStorage) থাকে।

## চালানো
- `index.html` ডাবল-ক্লিক করলেই চলে (ফোন/কম্পিউটার)।
- GitHub Pages-এ দিলে ফোনে "Add to Home screen" করে অ্যাপের মতো ব্যবহার করা যায় এবং Service Worker-এর কারণে অফলাইনেও খোলে।

## GitHub-এ তোলা
```bash
git init && git add . && git commit -m "Digital attendance app"
git branch -M main
git remote add origin https://github.com/<user>/<repo>.git
git push -u origin main
```
এরপর Repo → Settings → Pages → Source: **GitHub Actions**।

## ব্যাকআপ
"কারখানা → ব্যাকআপ" থেকে JSON এক্সপোর্ট/রিস্টোর। ব্রাউজারের ডাটা ক্লিয়ার করার আগে ব্যাকআপ নিন।
