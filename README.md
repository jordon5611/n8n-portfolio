# n8n Portfolio Site

A React-based portfolio website showcasing n8n automation workflows with filtering, search, and detailed workflow views.

## Features

- 📱 **Responsive Design** - Works on desktop, tablet, and mobile
- 🔍 **Search & Filtering** - Find workflows by category, complexity, or search terms
- 📊 **Detailed Metrics** - View success rates, execution times, and run statistics
- 🏷️ **Tag System** - Organized by tags and categories
- ⚡ **Fast Loading** - Optimized build with lazy loading
- 🎨 **Modern UI** - Clean design using Tailwind CSS

## Project Structure

```
portfolio-react/
├── public/
│   ├── images/           # Workflow screenshots
│   └── workflows.json    # Workflow data
├── src/
│   ├── components/
│   │   ├── Layout.jsx          # Site layout and navigation
│   │   └── WorkflowCard.jsx    # Workflow card component
│   ├── pages/
│   │   ├── Home.jsx            # Landing page
│   │   ├── Workflows.jsx       # Workflow listing with filters
│   │   └── WorkflowPage.jsx    # Individual workflow detail page
│   └── App.jsx                 # Main app component with routing
└── dist/                       # Production build output
```

## Getting Started

### Development

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Start development server**
   ```bash
   npm run dev
   ```

   The site will be available at `http://localhost:5173`

3. **Make changes**
   - Edit workflow data in `public/workflows.json`
   - Add workflow screenshots to `public/images/`
   - Modify components in `src/`

### Building for Production

```bash
npm run build
```

The production files will be in the `dist/` folder.

## Deployment

### Option 1: Netlify (Recommended)

1. **Drag and Drop**
   - Run `npm run build`
   - Drag the `dist/` folder to [Netlify Drop](https://app.netlify.com/drop)

2. **Git Integration**
   - Push your code to GitHub
   - Connect your repository to Netlify
   - Set build command: `npm run build`
   - Set publish directory: `dist`

### Option 2: Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel` in your project directory
3. Follow the prompts

### Option 3: GitHub Pages

1. Run `npm run build`
2. Deploy the `dist/` folder to GitHub Pages

## Customization

### Adding New Workflows

Edit `public/workflows.json`:

```json
{
  "id": "unique-id",
  "title": "Workflow Title",
  "description": "Detailed description of the workflow",
  "image": "/images/workflow-screenshot.png",
  "tags": ["tag1", "tag2", "tag3"],
  "category": "Category Name",
  "complexity": "simple|medium|complex",
  "runs": 1000,
  "successRate": 98.5,
  "avgExecutionTime": 45,
  "lastRun": "2024-11-01",
  "n8nVersion": "1.0.0",
  "nodeCount": 12,
  "connections": 8,
  "createdAt": "2024-09-15",
  "updatedAt": "2024-11-01"
}
```

### Adding Workflow Screenshots

1. Place screenshot images in `public/images/`
2. Reference them in the `image` field of your workflow data
3. Recommended size: 1200x800px
4. Format: PNG or JPG

### Styling

The site uses Tailwind CSS loaded via CDN. You can:
- Modify component styles directly in JSX files
- Add custom CSS in `src/index.css`
- Update Tailwind configuration if needed

## Performance

- ✅ Optimized images with lazy loading
- ✅ Minimal bundle size (~250KB gzipped)
- ✅ Fast build times
- ✅ SEO-friendly with proper meta tags

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Tech Stack

- **React 18** - UI framework
- **React Router** - Client-side routing
- **Tailwind CSS** - Utility-first CSS framework
- **Vite** - Build tool and development server

## License

MIT License - feel free to use this template for your own n8n portfolio!
