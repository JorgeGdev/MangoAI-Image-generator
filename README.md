# 🎨 MangoAI Image Generator

> AI-powered product photography studio that generates professional marketing images using Google Gemini AI

An intelligent image composition platform that combines product photos with scene backgrounds, applies custom color palettes, and generates Instagram-ready marketing materials using AI. Perfect for e-commerce, social media marketers, and content creators.

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://choosealicense.com/licenses/mit/)
[![Next.js](https://img.shields.io/badge/Next.js-14-black)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-blue)](https://www.typescriptlang.org/)

## ✨ Features

- **🤖 AI-Powered Generation**: Leverages Google Gemini 2.5 Flash for intelligent image composition
- **🎨 Custom Color Palettes**: Select up to 32 colors to match your brand identity
- **📸 Dual Image Upload**: Combine product and scene photos seamlessly
- **🎭 Multiple Style Presets**: Choose from various artistic styles and rendering modes
- **🔄 Variant Generation**: Creates 2 unique variations per generation for A/B testing
- **☁️ Cloud Storage**: Integrated with Supabase for asset management and database
- **📱 Instagram-Ready**: Outputs optimized 1080x1920 portrait images
- **🔐 User Authentication**: Secure login system powered by Supabase Auth
- **⚡ Real-time Processing**: Job queue system with status tracking
- **🖼️ Interactive Preview**: Polaroid-style frames for visual feedback

## 🚀 Tech Stack

### Frontend
- **Next.js 14** - React framework with App Router
- **React 18** - UI library
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **NextUI** - Component library
- **Framer Motion** - Animations
- **React Three Fiber** - 3D rendering (optional/future)

### Backend & AI
- **Google Gemini AI** - Image generation and composition
- **Sharp** - Image processing fallback
- **Supabase** - Database, Storage, and Authentication
- **Next.js API Routes** - Serverless functions

## 📋 Prerequisites

- Node.js 18+ and npm/yarn/pnpm
- Supabase account ([supabase.com](https://supabase.com))
- Google AI API key ([ai.google.dev](https://ai.google.dev))

## 🛠️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/JorgeGdev/MangoAI-Image-generator.git
cd MangoAI-Image-generator
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Variables

Create a `.env.local` file in the root directory:

```env
# Supabase Configuration
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key

# Google Gemini AI
GEMINI_API_KEY=your_gemini_api_key
GEMINI_MODEL=gemini-2.5-flash-image-preview
```

### 4. Supabase Setup

Create the following tables in your Supabase project:

#### `assets` table
```sql
create table assets (
  id uuid default gen_random_uuid() primary key,
  kind text not null, -- 'product' | 'scene' | 'render'
  bucket text not null,
  path text not null,
  width integer,
  height integer,
  size_bytes integer,
  mime text,
  created_at timestamp with time zone default now()
);
```

#### `jobs` table
```sql
create table jobs (
  id uuid default gen_random_uuid() primary key,
  product_asset_id uuid references assets(id),
  scene_asset_id uuid references assets(id),
  style_key text,
  palette text[],
  status text default 'queued', -- 'queued' | 'processing' | 'done' | 'error'
  meta jsonb,
  created_at timestamp with time zone default now()
);
```

#### `styles` table
```sql
create table styles (
  key text primary key,
  label text not null,
  params jsonb default '{}'::jsonb,
  created_at timestamp with time zone default now()
);
```

#### `renders` table
```sql
create table renders (
  id uuid default gen_random_uuid() primary key,
  job_id uuid references jobs(id),
  variant integer, -- 1 or 2
  render_asset_id uuid references assets(id),
  selected boolean default false,
  caption text,
  created_at timestamp with time zone default now()
);
```

#### Storage Buckets

Create three public storage buckets:
- `products` - For product images
- `scenes` - For background scenes
- `renders` - For generated outputs

### 5. Seed Initial Styles

Insert sample styles into the `styles` table:

```sql
insert into styles (key, label, params) values
('minimal', 'Minimal', '{"engine": "gemini", "prompt": "Clean minimal product photography with {{palette}} color scheme, professional studio lighting", "variants": 2}'),
('vibrant', 'Vibrant', '{"engine": "gemini", "prompt": "Bold vibrant product shot with {{palette}} colors, dynamic composition", "variants": 2}'),
('elegant', 'Elegant', '{"engine": "gemini", "prompt": "Elegant sophisticated product photography with {{palette}} tones, luxury aesthetic", "variants": 2}');
```

### 6. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 🚂 Deploying to Railway

### Option 1: Deploy via GitHub (Recommended)

1. **Push to GitHub**:
```bash
git remote add origin https://github.com/JorgeGdev/MangoAI-Image-generator.git
git branch -M main
git push -u origin main
```

2. **Connect to Railway**:
   - Go to [railway.app](https://railway.app)
   - Click "New Project" → "Deploy from GitHub repo"
   - Select `MangoAI-Image-generator`
   - Railway will auto-detect Next.js

3. **Add Environment Variables**:
   - In Railway dashboard → Variables tab
   - Add all variables from `.env.local`:
     - `NEXT_PUBLIC_SUPABASE_URL`
     - `NEXT_PUBLIC_SUPABASE_ANON_KEY`
     - `GEMINI_API_KEY`
     - `GEMINI_MODEL`

4. **Deploy**:
   - Railway will automatically build and deploy
   - Get your public URL from the dashboard

### Option 2: Deploy via Railway CLI

```bash
# Install Railway CLI
npm i -g @railway/cli

# Login
railway login

# Link project
railway link

# Deploy
railway up
```

## 📁 Project Structure

```
MangoAI-Image-generator/
├── app/
│   ├── layout.tsx              # Root layout with metadata
│   ├── page.tsx                # Main generator interface
│   └── api/
│       └── compose/
│           └── route.ts        # Image composition API endpoint
├── components/
│   ├── CardControls.tsx        # Upload controls for assets
│   ├── LoadingModal.tsx        # Processing feedback UI
│   ├── Palette32.tsx           # Color palette selector
│   ├── RenderPickerModal.tsx   # Variant selection modal
│   ├── StylePicker.tsx         # Style preset selector
│   ├── Uploader.tsx            # File upload component
│   └── UserAuth.tsx            # Authentication UI
├── lib/
│   ├── colorTexture.ts         # Color manipulation utilities
│   ├── image.ts                # Image processing helpers
│   ├── palette.ts              # Palette generation logic
│   ├── supabaseClient.ts       # Client-side Supabase instance
│   └── supabaseServer.ts       # Server-side Supabase instance
├── public/
│   └── assets/
│       └── images/             # Static assets and UI images
├── styles/
│   └── globals.css             # Global styles and Tailwind
└── package.json
```

## 🎯 Usage

1. **Login/Signup** - Authenticate with Supabase Auth
2. **Upload Product** - Add your product photo (transparent PNG recommended)
3. **Upload Scene** - Add a background/environment image
4. **Select Colors** - Choose up to 3 colors from the palette picker
5. **Choose Style** - Pick a rendering style (Minimal, Vibrant, Elegant, etc.)
6. **Generate** - Click "Generate image" and wait ~10-30 seconds
7. **Select Variant** - Choose between 2 AI-generated variations
8. **Download** - Save your Instagram-ready image!

## 🔧 Configuration

### Custom Styles

Add new styles to the `styles` table:

```sql
insert into styles (key, label, params) values
('neon', 'Neon', '{
  "engine": "gemini",
  "prompt": "Futuristic neon product photography with {{palette}} glowing effects",
  "negative": "blur, low quality, watermark",
  "variants": 2
}');
```

### Gemini Model Options

Edit `GEMINI_MODEL` in `.env.local`:
- `gemini-2.5-flash-image-preview` (default, faster)
- `gemini-2.0-pro-vision` (higher quality)

## ⚙️ How It Works

1. **Asset Upload**: Images are uploaded to Supabase Storage and tracked in the `assets` table
2. **Job Creation**: User selections create a job record with status `queued`
3. **Processing**: The `/api/compose` endpoint picks up queued jobs
4. **AI Generation**: 
   - **Gemini Mode**: Sends product + scene to Google Gemini with styled prompt
   - **Fallback Mode**: Uses Sharp for local image composition with gradients
5. **Variant Generation**: Creates 2 unique variations per job
6. **Storage**: Rendered images saved to `renders` bucket and tracked in database
7. **Selection**: User picks preferred variant via modal interface

## 🐛 Troubleshooting

### Images Not Loading
- Check Supabase Storage bucket permissions (should be public)
- Verify environment variables are set correctly
- Clear browser cache and restart dev server

### Gemini API Errors
- Verify `GEMINI_API_KEY` is valid
- Check API quota limits at [ai.google.dev](https://ai.google.dev)
- Ensure model name is correct

### Build Failures
- Run `npm install` to ensure all dependencies are installed
- Check Node.js version (18+ required)
- Verify TypeScript errors: `npm run lint`

### Railway Deployment Issues
- Ensure all environment variables are added in Railway dashboard
- Check build logs for specific errors
- Verify Supabase is accessible from Railway's network

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

**Jorge G**
- GitHub: [@JorgeGdev](https://github.com/JorgeGdev)
- Based on original work by Daffa Haidar Nabil Zufar

## 🙏 Acknowledgments

- Google Gemini AI for powerful image generation
- Supabase for backend infrastructure
- Next.js team for the amazing framework
- React Three Fiber community

## ⭐ Show Your Support

If this project helped you, please give it a ⭐ on [GitHub](https://github.com/JorgeGdev/MangoAI-Image-generator)!

---

Built with ❤️ using Next.js, Google Gemini AI, and Supabase
