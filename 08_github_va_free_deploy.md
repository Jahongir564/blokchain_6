# 8. Loyihani GitHub’ga yuklash va bepul serverlarda deploy qilish

## GitHub bosqichi
1. Lokal repository: `git init`
2. Fayllarni qo‘shish: `git add .`
3. Commit: `git commit -m "Initial project plan"`
4. GitHub’da `micasajeagar` akkauntida yangi repo ochish.
5. Remote ulash: `git remote add origin <repo_url>`
6. Push: `git push -u origin main`

## Bepul deploy variantlari
- Frontend: Vercel yoki Netlify
- Backend API: Render yoki Railway (free tier)
- PostgreSQL: Supabase (free)
- Blockchain: Sepolia/Polygon Amoy testnet
- IPFS: Pinata (free plan)

## Tavsiya etilgan CI/CD
- GitHub Actions: test + build + deploy trigger
- `main` branchga push bo‘lsa avtomatik deploy

## Natija
Loyiha versiya nazoratida bo‘ladi va bepul infratuzilmada demo sifatida doimiy ishlaydi.
