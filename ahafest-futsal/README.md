# Startup Futsal Ahafest 2026

## Deploy ke Vercel
1. Upload folder ini ke GitHub (atau jalankan `npx vercel` di folder ini).
2. Di vercel.com: Add New > Project > pilih repo > Deploy.
3. Buka Settings > Environment Variables, tambahkan:
   - Name:  APPS_SCRIPT_URL
   - Value: URL Web App Google Apps Script (akhiran /exec)
4. Redeploy (Deployments > ... > Redeploy) agar variabel terbaca.
