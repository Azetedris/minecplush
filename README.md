```index.tsx
import './index.css'
import React from "react";
import { render } from "react-dom";
import { App } from "./App";

render(<App />, document.getElementById("root"));

```
```App.tsx
import React from 'react';
import { HomePage } from './pages/HomePage';
export function App() {
  return <HomePage />;
}
```
```tailwind.config.js

/** @type {import('tailwindcss').Config} */
module.exports = {
  content: [
    "./src/**/*.{js,jsx,ts,tsx}",
    "./index.html",
    "./components/**/*.{js,jsx,ts,tsx}",
    "./pages/**/*.{js,jsx,ts,tsx}"
  ],
  theme: {
    extend: {
      fontFamily: {
        minecraft: ['"Press Start 2P"', 'cursive', 'monospace'],
      },
      colors: {
        mc: {
          grass: {
            light: '#7CB342', // Light green top
            DEFAULT: '#558B2F', // Side green
            dark: '#33691E', // Shadow
          },
          dirt: {
            light: '#8D6E63',
            DEFAULT: '#5D4037',
            dark: '#3E2723',
          },
          stone: {
            light: '#B0BEC5',
            DEFAULT: '#78909C',
            dark: '#546E7A',
          },
          gold: '#FDD835',
          diamond: '#29B6F6',
          redstone: '#E53935',
          sky: '#42A5F5',
        }
      },
      boxShadow: {
        'pixel-sm': '2px 2px 0px 0px rgba(0,0,0,0.5)',
        'pixel': '4px 4px 0px 0px rgba(0,0,0,0.5)',
        'pixel-lg': '8px 8px 0px 0px rgba(0,0,0,0.4)',
        'pixel-xl': '12px 12px 0px 0px rgba(0,0,0,0.3)',
      }
    },
  },
  plugins: [],
}

```
```index.css

@import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');

@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  font-family: 'Press Start 2P', cursive, monospace;
  background-color: #f0f0f0;
  image-rendering: pixelated;
}

/* Custom Scrollbar */
::-webkit-scrollbar {
  width: 12px;
}

::-webkit-scrollbar-track {
  background: #5D4037;
}

::-webkit-scrollbar-thumb {
  background: #7CB342;
  border: 2px solid #33691E;
}

::-webkit-scrollbar-thumb:hover {
  background: #558B2F;
}

/* Pixelated Background Patterns */
.bg-minecraft-dirt {
  background-color: #5D4037;
  background-image: 
    linear-gradient(45deg, #4E342E 25%, transparent 25%, transparent 75%, #4E342E 75%, #4E342E),
    linear-gradient(45deg, #4E342E 25%, transparent 25%, transparent 75%, #4E342E 75%, #4E342E);
  background-size: 20px 20px;
  background-position: 0 0, 10px 10px;
}

.bg-minecraft-sky {
  background-color: #42A5F5;
  background-image: 
    radial-gradient(white 15%, transparent 16%),
    radial-gradient(white 15%, transparent 16%);
  background-size: 60px 60px;
  background-position: 0 0, 30px 30px;
  opacity: 0.8;
}

.text-shadow-pixel {
  text-shadow: 2px 2px 0px #000000;
}

.text-shadow-pixel-lg {
  text-shadow: 4px 4px 0px #000000;
}

```
```components/ui/PixelButton.tsx
import React from 'react'
import { motion } from 'framer-motion'
interface PixelButtonProps
  extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'danger' | 'gold'
  size?: 'sm' | 'md' | 'lg'
  children: React.ReactNode
}
export function PixelButton({
  variant = 'primary',
  size = 'md',
  className = '',
  children,
  ...props
}: PixelButtonProps) {
  const variants = {
    primary:
      'bg-mc-grass-light border-mc-grass-dark text-white hover:bg-mc-grass',
    secondary:
      'bg-mc-dirt-light border-mc-dirt-dark text-white hover:bg-mc-dirt',
    danger: 'bg-mc-redstone border-red-900 text-white hover:bg-red-600',
    gold: 'bg-mc-gold border-yellow-700 text-yellow-900 hover:bg-yellow-300',
  }
  const sizes = {
    sm: 'px-3 py-2 text-xs border-b-4 border-r-4',
    md: 'px-6 py-3 text-sm border-b-4 border-r-4',
    lg: 'px-8 py-4 text-base border-b-8 border-r-8',
  }
  return (
    <motion.button
      whileHover={{
        scale: 1.02,
      }}
      whileTap={{
        scale: 0.95,
        y: 2,
      }}
      className={`
        relative font-minecraft uppercase tracking-wider
        border-t-4 border-l-4 border-t-white/30 border-l-white/30
        active:border-t-0 active:border-l-0 active:border-b-0 active:border-r-0
        ${variants[variant]}
        ${sizes[size]}
        ${className}
      `}
      {...props}
    >
      {children}
    </motion.button>
  )
}

```
```components/ProductCard.tsx
import React from 'react'
import { motion } from 'framer-motion'
import { ShoppingCart, Star } from 'lucide-react'
import { PixelButton } from './ui/PixelButton'
export interface Product {
  id: string
  name: string
  price: number
  imageColor: string
  category: string
  rating: number
}
interface ProductCardProps {
  product: Product
  index: number
}
export function ProductCard({ product, index }: ProductCardProps) {
  return (
    <motion.div
      initial={{
        opacity: 0,
        y: 50,
      }}
      whileInView={{
        opacity: 1,
        y: 0,
      }}
      viewport={{
        once: true,
      }}
      transition={{
        duration: 0.5,
        delay: index * 0.1,
      }}
      whileHover={{
        y: -10,
      }}
      className="group relative bg-white border-4 border-black shadow-pixel hover:shadow-pixel-lg transition-shadow duration-200"
    >
      {/* Product Image Area - Pixelated Placeholder */}
      <div
        className={`h-48 w-full border-b-4 border-black flex items-center justify-center relative overflow-hidden`}
        style={{
          backgroundColor: product.imageColor,
        }}
      >
        <div className="absolute inset-0 opacity-20 bg-[url('https://www.transparenttextures.com/patterns/pixel-weave.png')]"></div>
        <span
          className="text-6xl filter drop-shadow-md animate-bounce"
          style={{
            animationDuration: '3s',
          }}
        >
          {product.category === 'plush' && '🧸'}
          {product.category === 'tool' && '⚔️'}
          {product.category === 'figure' && '🧍'}
          {product.category === 'set' && '🏰'}
        </span>

        {/* New tag */}
        {index < 2 && (
          <div className="absolute top-2 right-2 bg-mc-gold border-2 border-black px-2 py-1 text-[10px] text-black animate-pulse">
            NEW!
          </div>
        )}
      </div>

      {/* Content */}
      <div className="p-4 space-y-4 bg-mc-stone-light/20">
        <div>
          <h3 className="text-sm leading-tight mb-1 min-h-[40px]">
            {product.name}
          </h3>
          <div className="flex items-center space-x-1 mb-2">
            {[...Array(5)].map((_, i) => (
              <Star
                key={i}
                size={12}
                className={
                  i < product.rating
                    ? 'fill-mc-gold text-mc-gold'
                    : 'text-gray-400'
                }
              />
            ))}
          </div>
        </div>

        <div className="flex items-center justify-between">
          <span className="text-mc-gold text-lg drop-shadow-sm text-shadow-pixel font-bold">
            ${product.price}
          </span>
          <PixelButton size="sm" variant="primary" className="!py-1 !px-2">
            <ShoppingCart size={14} />
          </PixelButton>
        </div>
      </div>
    </motion.div>
  )
}

```
```components/Hero.tsx
import React from 'react'
import { motion } from 'framer-motion'
import { PixelButton } from './ui/PixelButton'
export function Hero() {
  return (
    <section className="relative w-full min-h-[600px] flex items-center justify-center overflow-hidden bg-mc-sky">
      {/* Pixelated Clouds/Sky Background */}
      <div className="absolute inset-0 bg-mc-sky">
        <div
          className="absolute top-10 left-10 w-32 h-12 bg-white/80 opacity-80"
          style={{
            clipPath: 'polygon(20% 0%, 80% 0%, 100% 100%, 0% 100%)',
          }}
        ></div>
        <div
          className="absolute top-20 right-20 w-48 h-16 bg-white/80 opacity-60"
          style={{
            clipPath: 'polygon(10% 0%, 90% 0%, 100% 100%, 0% 100%)',
          }}
        ></div>
        <div
          className="absolute top-40 left-1/4 w-24 h-8 bg-white/80 opacity-40"
          style={{
            clipPath: 'polygon(15% 0%, 85% 0%, 100% 100%, 0% 100%)',
          }}
        ></div>
      </div>

      {/* Ground Layer */}
      <div className="absolute bottom-0 w-full h-32 bg-mc-dirt border-t-8 border-mc-grass-light">
        <div className="w-full h-4 bg-mc-grass-dark"></div>
      </div>

      {/* Content Container */}
      <div className="relative z-10 container mx-auto px-4 text-center">
        <motion.div
          initial={{
            scale: 0.5,
            opacity: 0,
          }}
          animate={{
            scale: 1,
            opacity: 1,
          }}
          transition={{
            type: 'spring',
            bounce: 0.5,
          }}
          className="mb-8 inline-block"
        >
          <h1 className="text-4xl md:text-6xl lg:text-7xl text-white text-shadow-pixel-lg leading-tight mb-4">
            EPIC
            <br />
            <span className="text-mc-grass-light">MINECRAFT</span>
            <br />
            TOYS
          </h1>
        </motion.div>

        <motion.p
          initial={{
            y: 20,
            opacity: 0,
          }}
          animate={{
            y: 0,
            opacity: 1,
          }}
          transition={{
            delay: 0.3,
          }}
          className="text-white text-sm md:text-lg mb-10 text-shadow-pixel max-w-2xl mx-auto bg-black/30 p-4 border-2 border-white/20 backdrop-blur-sm"
        >
          Build your collection block by block. The finest pixelated merchandise
          in the Overworld.
        </motion.p>

        <motion.div
          initial={{
            y: 20,
            opacity: 0,
          }}
          animate={{
            y: 0,
            opacity: 1,
          }}
          transition={{
            delay: 0.5,
          }}
          className="flex flex-col sm:flex-row gap-4 justify-center items-center"
        >
          <PixelButton size="lg" variant="primary" className="w-full sm:w-auto">
            SHOP NOW
          </PixelButton>
          <PixelButton
            size="lg"
            variant="secondary"
            className="w-full sm:w-auto"
          >
            VIEW SETS
          </PixelButton>
        </motion.div>
      </div>

      {/* Decorative Floating Blocks */}
      <motion.div
        animate={{
          y: [0, -20, 0],
        }}
        transition={{
          repeat: Infinity,
          duration: 4,
          ease: 'easeInOut',
        }}
        className="absolute left-10 bottom-40 w-16 h-16 bg-mc-gold border-4 border-yellow-700 shadow-pixel hidden md:block"
      />
      <motion.div
        animate={{
          y: [0, -15, 0],
        }}
        transition={{
          repeat: Infinity,
          duration: 3,
          ease: 'easeInOut',
          delay: 1,
        }}
        className="absolute right-20 top-40 w-12 h-12 bg-mc-diamond border-4 border-blue-700 shadow-pixel hidden md:block"
      />
    </section>
  )
}

```
```components/Features.tsx
import React from 'react'
import { motion } from 'framer-motion'
import { Truck, ShieldCheck, Gift } from 'lucide-react'
const features = [
  {
    icon: <ShieldCheck size={32} />,
    title: 'Official Merch',
    desc: '100% Authentic Mojang licensed gear',
    color: 'bg-mc-diamond',
    borderColor: 'border-blue-700',
  },
  {
    icon: <Truck size={32} />,
    title: 'Fast Shipping',
    desc: 'Teleported directly to your inventory',
    color: 'bg-mc-gold',
    borderColor: 'border-yellow-700',
  },
  {
    icon: <Gift size={32} />,
    title: 'Gift Ready',
    desc: 'Wrapped in pixel-perfect packaging',
    color: 'bg-mc-redstone',
    borderColor: 'border-red-900',
  },
]
export function Features() {
  return (
    <section className="py-16 px-4 bg-mc-stone-light">
      <div className="container mx-auto max-w-6xl">
        <div className="grid grid-cols-1 md:grid-cols-3 gap-8">
          {features.map((feature, idx) => (
            <motion.div
              key={idx}
              initial={{
                opacity: 0,
                y: 20,
              }}
              whileInView={{
                opacity: 1,
                y: 0,
              }}
              viewport={{
                once: true,
              }}
              transition={{
                delay: idx * 0.2,
              }}
              whileHover={{
                scale: 1.05,
                rotate: idx % 2 === 0 ? 1 : -1,
              }}
              className={`
                ${feature.color} 
                border-4 ${feature.borderColor} 
                p-8 
                shadow-pixel 
                flex flex-col items-center text-center
                text-white
              `}
            >
              <div className="mb-4 p-4 bg-black/20 rounded-none border-2 border-white/30">
                {feature.icon}
              </div>
              <h3 className="text-lg mb-2 text-shadow-pixel">
                {feature.title}
              </h3>
              <p className="text-xs opacity-90 leading-relaxed font-sans font-bold">
                {feature.desc}
              </p>
            </motion.div>
          ))}
        </div>
      </div>
    </section>
  )
}

```
```components/Footer.tsx
import React from 'react'
import { Github, Twitter, Instagram } from 'lucide-react'
export function Footer() {
  return (
    <footer className="bg-mc-dirt-dark border-t-8 border-mc-grass text-white pt-16 pb-8">
      <div className="container mx-auto px-4">
        <div className="grid grid-cols-1 md:grid-cols-4 gap-8 mb-12">
          <div className="col-span-1 md:col-span-2">
            <h2 className="text-2xl text-mc-grass-light mb-4 text-shadow-pixel">
              BLOCK TOYS
            </h2>
            <p className="text-xs text-gray-300 leading-loose max-w-md font-sans">
              The ultimate destination for Minecraft enthusiasts. We craft the
              best pixelated experiences in the physical world. Not affiliated
              with Mojang Studios.
            </p>
          </div>

          <div>
            <h3 className="text-mc-gold mb-4 text-sm">INVENTORY</h3>
            <ul className="space-y-2 text-xs font-sans text-gray-300">
              <li className="hover:text-white cursor-pointer hover:translate-x-1 transition-transform">
                New Arrivals
              </li>
              <li className="hover:text-white cursor-pointer hover:translate-x-1 transition-transform">
                Best Sellers
              </li>
              <li className="hover:text-white cursor-pointer hover:translate-x-1 transition-transform">
                Plushies
              </li>
              <li className="hover:text-white cursor-pointer hover:translate-x-1 transition-transform">
                Accessories
              </li>
            </ul>
          </div>

          <div>
            <h3 className="text-mc-gold mb-4 text-sm">SERVER INFO</h3>
            <ul className="space-y-2 text-xs font-sans text-gray-300">
              <li className="hover:text-white cursor-pointer hover:translate-x-1 transition-transform">
                About Us
              </li>
              <li className="hover:text-white cursor-pointer hover:translate-x-1 transition-transform">
                Shipping Policy
              </li>
              <li className="hover:text-white cursor-pointer hover:translate-x-1 transition-transform">
                Returns
              </li>
              <li className="hover:text-white cursor-pointer hover:translate-x-1 transition-transform">
                Contact Support
              </li>
            </ul>
          </div>
        </div>

        <div className="border-t-4 border-mc-dirt pt-8 flex flex-col md:flex-row justify-between items-center gap-4">
          <p className="text-[10px] text-gray-400 font-sans">
            © {new Date().getFullYear()} Block Toys Store. Crafted with ❤️ and
            pixels.
          </p>
          <div className="flex space-x-4">
            <div className="p-2 bg-mc-dirt hover:bg-mc-grass cursor-pointer transition-colors border-2 border-black">
              <Twitter size={16} />
            </div>
            <div className="p-2 bg-mc-dirt hover:bg-mc-grass cursor-pointer transition-colors border-2 border-black">
              <Instagram size={16} />
            </div>
            <div className="p-2 bg-mc-dirt hover:bg-mc-grass cursor-pointer transition-colors border-2 border-black">
              <Github size={16} />
            </div>
          </div>
        </div>
      </div>
    </footer>
  )
}

```
```pages/HomePage.tsx
import React from 'react'
import { Hero } from '../components/Hero'
import { Features } from '../components/Features'
import { ProductCard, Product } from '../components/ProductCard'
import { Footer } from '../components/Footer'
import { PixelButton } from '../components/ui/PixelButton'
const SAMPLE_PRODUCTS: Product[] = [
  {
    id: '1',
    name: 'Creeper Plush',
    price: 24.99,
    imageColor: '#4CAF50',
    category: 'plush',
    rating: 5,
  },
  {
    id: '2',
    name: 'Diamond Sword',
    price: 19.99,
    imageColor: '#29B6F6',
    category: 'tool',
    rating: 4,
  },
  {
    id: '3',
    name: 'Steve Figure',
    price: 14.99,
    imageColor: '#03A9F4',
    category: 'figure',
    rating: 5,
  },
  {
    id: '4',
    name: 'Ender Dragon',
    price: 49.99,
    imageColor: '#9C27B0',
    category: 'set',
    rating: 5,
  },
  {
    id: '5',
    name: 'TNT Alarm Clock',
    price: 29.99,
    imageColor: '#F44336',
    category: 'tool',
    rating: 4,
  },
  {
    id: '6',
    name: 'Piggy Bank',
    price: 12.99,
    imageColor: '#F06292',
    category: 'figure',
    rating: 5,
  },
  {
    id: '7',
    name: 'Torch Light',
    price: 18.99,
    imageColor: '#FFC107',
    category: 'tool',
    rating: 3,
  },
  {
    id: '8',
    name: 'Chest Storage',
    price: 34.99,
    imageColor: '#795548',
    category: 'set',
    rating: 5,
  },
]
export function HomePage() {
  return (
    <div className="min-h-screen flex flex-col font-minecraft bg-mc-stone-light/10">
      {/* Navigation Bar */}
      <nav className="sticky top-0 z-50 bg-mc-stone-dark border-b-4 border-black px-4 py-3 shadow-pixel">
        <div className="container mx-auto flex justify-between items-center">
          <div className="flex items-center gap-2">
            <div className="w-8 h-8 bg-mc-grass border-2 border-white"></div>
            <span className="text-white text-sm md:text-base text-shadow-pixel">
              BLOCK TOYS
            </span>
          </div>
          <div className="hidden md:flex space-x-6 text-xs text-gray-200">
            <a
              href="#"
              className="hover:text-mc-gold hover:underline decoration-2 underline-offset-4"
            >
              HOME
            </a>
            <a
              href="#"
              className="hover:text-mc-gold hover:underline decoration-2 underline-offset-4"
            >
              SHOP
            </a>
            <a
              href="#"
              className="hover:text-mc-gold hover:underline decoration-2 underline-offset-4"
            >
              SETS
            </a>
            <a
              href="#"
              className="hover:text-mc-gold hover:underline decoration-2 underline-offset-4"
            >
              SALE
            </a>
          </div>
          <PixelButton size="sm" variant="gold" className="!py-1">
            CART (0)
          </PixelButton>
        </div>
      </nav>

      <Hero />

      <Features />

      {/* Products Section */}
      <section className="py-20 px-4 bg-white relative">
        {/* Decorative Background Pattern */}
        <div className="absolute inset-0 opacity-5 bg-[radial-gradient(#000_1px,transparent_1px)] [background-size:16px_16px]"></div>

        <div className="container mx-auto relative z-10">
          <div className="flex flex-col md:flex-row justify-between items-end mb-12 gap-4">
            <div>
              <h2 className="text-2xl md:text-3xl mb-2 text-mc-dirt-dark">
                POPULAR ITEMS
              </h2>
              <div className="h-2 w-24 bg-mc-grass"></div>
            </div>
            <div className="flex gap-2">
              <PixelButton size="sm" variant="secondary">
                ALL
              </PixelButton>
              <PixelButton size="sm" variant="primary">
                TOYS
              </PixelButton>
              <PixelButton size="sm" variant="primary">
                PLUSH
              </PixelButton>
            </div>
          </div>

          <div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8">
            {SAMPLE_PRODUCTS.map((product, index) => (
              <ProductCard key={product.id} product={product} index={index} />
            ))}
          </div>

          <div className="mt-16 text-center">
            <PixelButton size="lg" variant="primary">
              LOAD MORE CHUNKS
            </PixelButton>
          </div>
        </div>
      </section>

      {/* Newsletter Section */}
      <section className="py-16 px-4 bg-mc-dirt text-center border-y-8 border-mc-grass">
        <div className="container mx-auto max-w-2xl bg-black/20 p-8 border-4 border-black/30 backdrop-blur-sm">
          <h2 className="text-2xl text-white mb-4 text-shadow-pixel">
            JOIN THE SERVER
          </h2>
          <p className="text-gray-200 mb-8 text-xs font-sans">
            Subscribe for updates on new drops, rare items, and exclusive
            crafting recipes.
          </p>
          <div className="flex flex-col sm:flex-row gap-4">
            <input
              type="email"
              placeholder="Enter your email..."
              className="flex-1 p-4 bg-white border-4 border-gray-400 focus:border-mc-gold outline-none font-sans text-sm"
            />
            <PixelButton variant="gold">SUBSCRIBE</PixelButton>
          </div>
        </div>
      </section>

      <Footer />
    </div>
  )
}

```
