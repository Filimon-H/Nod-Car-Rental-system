about section is this
"use client";

import Image from "next/image";
import { Check, Play } from "lucide-react";

export default function About() {
  return (
    <section id="about" className="py-24 bg-dark-100">
      <div className="container mx-auto px-4 lg:px-8">
        <div className="grid lg:grid-cols-2 gap-12 items-center">
          {/* Left Content */}
          <div>
            <span className="text-gold text-sm tracking-[0.3em] uppercase mb-4 block">
              RENTAX
            </span>
            <h2 className="text-3xl md:text-4xl lg:text-5xl font-bold text-white mb-2">
              We Are More Than
            </h2>
            <h2 className="text-3xl md:text-4xl lg:text-5xl font-bold text-gold mb-6">
              A Car Rental Company
            </h2>
            <p className="text-gray-400 mb-8 leading-relaxed">
              Car repair quisque sodales dui ut varius vestibulum drana tortor turpis
              porttiton tellus eu euismod nisl massa nutodio in the miss volume place
              urna lacinia eros nunta urna mauris vehicula rutrum in the miss on volume
              interdum.
            </p>
            <ul className="space-y-4 mb-8">
              <li className="flex items-center gap-3">
                <div className="w-6 h-6 rounded-full border border-gold flex items-center justify-center">
                  <Check className="w-3 h-3 text-gold" />
                </div>
                <span className="text-gray-300">Sports and Luxury Cars</span>
              </li>
              <li className="flex items-center gap-3">
                <div className="w-6 h-6 rounded-full border border-gold flex items-center justify-center">
                  <Check className="w-3 h-3 text-gold" />
                </div>
                <span className="text-gray-300">Economy Cars</span>
              </li>
            </ul>
            <button type="button" className="btn-gold px-8 py-4 rounded-full">
              Read More
            </button>
          </div>

          {/* Right Image */}
          <div className="relative">
            <div className="relative rounded-2xl overflow-hidden">
              <Image
                src="https://ext.same-assets.com/827312978/2165923474.jpeg"
                alt="About Renax"
                width={600}
                height={700}
                className="w-full h-auto object-cover"
              />
              {/* Play Button */}
              <a
                href="https://youtu.be/1LxcTt1adfY"
                target="_blank"
                rel="noopener noreferrer"
                className="absolute bottom-8 left-8 w-16 h-16 bg-gold rounded-full flex items-center justify-center hover:bg-gold-light transition-colors"
              >
                <Play className="w-6 h-6 text-black fill-black" />
              </a>
            </div>
          </div>
        </div>
      </div>
    </section>
  );
}



blog section is this
"use client";

import Image from "next/image";
import { ArrowRight } from "lucide-react";

const posts = [
  {
    id: 1,
    category: "Airport",
    title: "How to Rent a Car at the Airport Terminal?",
    date: { day: "23", month: "Apr" },
    image: "https://ext.same-assets.com/827312978/2442046957.jpeg",
  },
  {
    id: 2,
    category: "Travel",
    title: "Top 10 Scenic Road Trips for Your Next Adventure",
    date: { day: "18", month: "Apr" },
    image: "https://ext.same-assets.com/827312978/898128096.jpeg",
  },
  {
    id: 3,
    category: "Tips",
    title: "Essential Things to Check Before Renting a Car",
    date: { day: "12", month: "Apr" },
    image: "https://ext.same-assets.com/827312978/344592956.jpeg",
  },
];

export default function Blog() {
  return (
    <section id="blog" className="py-24 bg-dark-100">
      {/* Section Divider */}
      <div className="section-divider mb-16" />

      <div className="container mx-auto px-4 lg:px-8">
        {/* Section Header */}
        <div className="text-center mb-16">
          <span className="text-gold text-sm tracking-[0.3em] uppercase mb-4 block">
            OUR BLOG
          </span>
          <h2 className="text-3xl md:text-4xl lg:text-5xl font-bold">
            <span className="text-white">Latest </span>
            <span className="text-gold">News</span>
          </h2>
        </div>

        {/* Blog Grid */}
        <div className="grid md:grid-cols-3 gap-6">
          {posts.map((post) => (
            <div
              key={post.id}
              className="group bg-dark-200 rounded-2xl overflow-hidden card-hover"
            >
              {/* Image */}
              <div className="relative h-56 overflow-hidden">
                <Image
                  src={post.image}
                  alt={post.title}
                  fill
                  className="object-cover transition-transform duration-500 group-hover:scale-110"
                />
                {/* Date Badge */}
                <div className="absolute top-4 left-4 bg-gold text-black px-4 py-2 rounded-lg text-center">
                  <span className="block text-2xl font-bold leading-none">{post.date.day}</span>
                  <span className="text-xs uppercase">{post.date.month}</span>
                </div>
              </div>

              {/* Content */}
              <div className="p-6">
                <span className="text-gold text-sm">{post.category}</span>
                <h3 className="text-xl font-semibold text-white mt-2 mb-4 group-hover:text-gold transition-colors">
                  {post.title}
                </h3>
                <button type="button" className="flex items-center gap-2 text-gray-400 hover:text-gold transition-colors">
                  Read More
                  <ArrowRight className="w-4 h-4" />
                </button>
              </div>
            </div>
          ))}
        </div>

        {/* Pagination Dots */}
        <div className="flex justify-center gap-2 mt-8">
          <div className="w-3 h-3 rounded-full bg-gold" />
          <div className="w-3 h-3 rounded-full bg-white/30" />
        </div>
      </div>
    </section>
  );
}

booking section is this
"use client";

import { ChevronDown, Calendar } from "lucide-react";

export default function BookingForm() {
  return (
    <section className="py-16 bg-dark-200">
      <div className="container mx-auto px-4 lg:px-8">
        {/* Section Header */}
        <div className="text-center mb-12">
          <span className="text-gold text-sm tracking-[0.3em] uppercase mb-4 block">
            RENT NOW
          </span>
          <h2 className="text-3xl md:text-4xl font-bold text-white">
            Book Auto Rental
          </h2>
        </div>

        {/* Booking Form */}
        <div className="bg-dark-300 rounded-2xl p-6 lg:p-8">
          <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-6 gap-4">
            {/* Car Type */}
            <div className="relative">
              <label className="text-gray-400 text-sm mb-2 block">Choose Car Type</label>
              <div className="flex items-center justify-between bg-transparent border border-gray-600 rounded-lg px-4 py-3 cursor-pointer hover:border-gold transition-colors">
                <span className="text-gray-300">Choose Car Type</span>
                <ChevronDown className="w-4 h-4 text-gray-400" />
              </div>
            </div>

            {/* Pick Up Location */}
            <div className="relative">
              <label className="text-gray-400 text-sm mb-2 block">Pick Up Location</label>
              <div className="flex items-center justify-between bg-transparent border border-gray-600 rounded-lg px-4 py-3 cursor-pointer hover:border-gold transition-colors">
                <span className="text-gray-300">Pick Up Location</span>
                <ChevronDown className="w-4 h-4 text-gray-400" />
              </div>
            </div>

            {/* Pick Up Date */}
            <div className="relative">
              <label className="text-gray-400 text-sm mb-2 block">Pick Up Date</label>
              <div className="flex items-center justify-between bg-transparent border border-gray-600 rounded-lg px-4 py-3 cursor-pointer hover:border-gold transition-colors">
                <span className="text-gray-300">Pick Up Date</span>
                <Calendar className="w-4 h-4 text-gold" />
              </div>
            </div>

            {/* Drop Off Location */}
            <div className="relative">
              <label className="text-gray-400 text-sm mb-2 block">Drop Off Location</label>
              <div className="flex items-center justify-between bg-transparent border border-gray-600 rounded-lg px-4 py-3 cursor-pointer hover:border-gold transition-colors">
                <span className="text-gray-300">Drop Off Location</span>
                <ChevronDown className="w-4 h-4 text-gray-400" />
              </div>
            </div>

            {/* Return Date */}
            <div className="relative">
              <label className="text-gray-400 text-sm mb-2 block">Return Date</label>
              <div className="flex items-center justify-between bg-transparent border border-gray-600 rounded-lg px-4 py-3 cursor-pointer hover:border-gold transition-colors">
                <span className="text-gray-300">Return Date</span>
                <Calendar className="w-4 h-4 text-gold" />
              </div>
            </div>

            {/* Submit Button */}
            <div className="flex items-end">
              <button
                type="button"
                className="w-full bg-gold text-black font-semibold py-4 rounded-full hover:bg-gold-light transition-colors"
              >
                Rent Now
              </button>
            </div>
          </div>
        </div>
      </div>
    </section>
  );
}

brandlogos is this

"use client";

import Image from "next/image";

const brands = [
  { name: "Lamborghini", logo: "https://ext.same-assets.com/827312978/4005394627.png" },
  { name: "Rolls Royce", logo: "https://ext.same-assets.com/827312978/2350247452.png" },
  { name: "Porsche", logo: "https://ext.same-assets.com/827312978/1025977264.png" },
  { name: "Maserati", logo: "https://ext.same-assets.com/827312978/4026813600.png" },
  { name: "Land Rover", logo: "https://ext.same-assets.com/827312978/1838546022.png" },
  { name: "Mini", logo: "https://ext.same-assets.com/827312978/465124206.png" },
];

export default function BrandLogos() {
  return (
    <section className="py-16 bg-dark-300 border-t border-b border-gray-800">
      <div className="container mx-auto px-4 lg:px-8">
        <div className="flex flex-wrap justify-center items-center gap-8 md:gap-16">
          {brands.map((brand) => (
            <div
              key={brand.name}
              className="opacity-60 hover:opacity-100 transition-opacity grayscale hover:grayscale-0"
            >
              <Image
                src={brand.logo}
                alt={brand.name}
                width={100}
                height={50}
                className="h-12 w-auto object-contain"
              />
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}
car feleet is this
"use client";

import { useRef } from "react";
import Image from "next/image";
import { ChevronLeft, ChevronRight } from "lucide-react";

const cars = [
  {
    id: 1,
    name: "Rolls Royce Cullinan",
    seats: 4,
    transmission: "Auto",
    bags: 4,
    age: 25,
    price: 900,
    image: "https://ext.same-assets.com/827312978/2437275319.jpeg",
  },
  {
    id: 2,
    name: "Bentley Continental",
    seats: 4,
    transmission: "Auto",
    bags: 2,
    age: 25,
    price: 500,
    image: "https://ext.same-assets.com/827312978/1727984465.jpeg",
  },
  {
    id: 3,
    name: "Audi RS7 Sportback",
    seats: 4,
    transmission: "Auto",
    bags: 2,
    age: 25,
    price: 450,
    image: "https://ext.same-assets.com/827312978/615778102.jpeg",
  },
  {
    id: 4,
    name: "AUDI Q8",
    seats: 4,
    transmission: "Auto",
    bags: 3,
    age: 25,
    price: 450,
    image: "https://ext.same-assets.com/827312978/2693220535.jpeg",
  },
  {
    id: 5,
    name: "Lamborghini Urus",
    seats: 4,
    transmission: "Auto",
    bags: 2,
    age: 25,
    price: 750,
    image: "https://ext.same-assets.com/827312978/1474704332.jpeg",
  },
  {
    id: 6,
    name: "Bugatti Mistral W16",
    seats: 2,
    transmission: "Auto",
    bags: 2,
    age: 25,
    price: 800,
    image: "https://ext.same-assets.com/827312978/3401952982.jpeg",
  },
];

export default function CarFleet() {
  const scrollRef = useRef<HTMLDivElement>(null);

  const scroll = (direction: "left" | "right") => {
    if (scrollRef.current) {
      const scrollAmount = 400;
      scrollRef.current.scrollBy({
        left: direction === "left" ? -scrollAmount : scrollAmount,
        behavior: "smooth",
      });
    }
  };

  return (
    <section id="cars" className="py-24 bg-dark-100">
      <div className="container mx-auto px-4 lg:px-8">
        {/* Section Header */}
        <div className="text-center mb-16">
          <span className="text-gold text-sm tracking-[0.3em] uppercase mb-4 block">
            SELECT YOUR CAR
          </span>
          <h2 className="text-3xl md:text-4xl lg:text-5xl font-bold">
            <span className="text-white">Luxury </span>
            <span className="text-gold">Car Fleet</span>
          </h2>
        </div>

        {/* Cars Carousel */}
        <div className="relative">
          {/* Navigation Buttons */}
          <button
            type="button"
            onClick={() => scroll("left")}
            className="absolute left-0 top-1/2 -translate-y-1/2 z-10 w-12 h-12 bg-dark-300 rounded-full flex items-center justify-center hover:bg-gold transition-colors group"
          >
            <ChevronLeft className="w-6 h-6 text-white group-hover:text-black" />
          </button>
          <button
            type="button"
            onClick={() => scroll("right")}
            className="absolute right-0 top-1/2 -translate-y-1/2 z-10 w-12 h-12 bg-dark-300 rounded-full flex items-center justify-center hover:bg-gold transition-colors group"
          >
            <ChevronRight className="w-6 h-6 text-white group-hover:text-black" />
          </button>

          {/* Cars Container */}
          <div
            ref={scrollRef}
            className="flex gap-6 overflow-x-auto hide-scrollbar px-16"
          >
            {cars.map((car) => (
              <div
                key={car.id}
                className="flex-shrink-0 w-[350px] bg-dark-200 rounded-2xl overflow-hidden card-hover"
              >
                <div className="relative h-48">
                  <Image
                    src={car.image}
                    alt={car.name}
                    fill
                    className="object-cover"
                  />
                </div>
                <div className="p-6">
                  <h3 className="text-xl font-semibold text-white mb-3">{car.name}</h3>
                  <div className="flex flex-wrap gap-4 text-gray-400 text-sm mb-4">
                    <span>{car.seats} Seats</span>
                    <span>{car.transmission}</span>
                    <span>{car.bags} Bags</span>
                    <span>Age {car.age}</span>
                  </div>
                  <div className="flex items-center justify-between">
                    <button type="button" className="btn-gold px-6 py-2 rounded-full text-sm">
                      Details
                    </button>
                    <div className="text-right">
                      <span className="text-gold text-2xl font-bold">${car.price}</span>
                      <span className="text-gray-400 text-sm">/day</span>
                    </div>
                  </div>
                </div>
              </div>
            ))}
          </div>
        </div>
      </div>
    </section>
  );
}

car types is this
"use client";

import Image from "next/image";
import { ArrowRight } from "lucide-react";

const carTypes = [
  {
    id: 1,
    name: "Luxury Cars",
    image: "https://ext.same-assets.com/827312978/250598173.jpeg",
  },
  {
    id: 2,
    name: "Sport Cars",
    image: "https://ext.same-assets.com/827312978/2838408109.jpeg",
  },
  {
    id: 3,
    name: "SUV",
    image: "https://ext.same-assets.com/827312978/90024058.jpeg",
  },
];

export default function CarTypes() {
  return (
    <section className="py-24 bg-dark">
      {/* Section Divider */}
      <div className="section-divider mb-16" />

      <div className="container mx-auto px-4 lg:px-8">
        {/* Section Header */}
        <div className="text-center mb-16">
          <span className="text-gold text-sm tracking-[0.3em] uppercase mb-4 block">
            CATEGORIES
          </span>
          <h2 className="text-3xl md:text-4xl lg:text-5xl font-bold">
            <span className="text-white">Rental </span>
            <span className="text-gold">Car Types</span>
          </h2>
        </div>

        {/* Car Types Grid */}
        <div className="grid md:grid-cols-3 gap-6">
          {carTypes.map((type) => (
            <div
              key={type.id}
              className="group relative rounded-2xl overflow-hidden h-96 card-hover"
            >
              <Image
                src={type.image}
                alt={type.name}
                fill
                className="object-cover transition-transform duration-500 group-hover:scale-110"
              />
              <div className="absolute inset-0 bg-gradient-to-t from-black/80 via-black/20 to-transparent" />
              <div className="absolute top-6 left-6">
                <h3 className="text-2xl font-bold text-white">{type.name}</h3>
              </div>
              <div className="absolute bottom-6 left-6">
                <button
                  type="button"
                  className="w-14 h-14 rounded-full border border-gold flex items-center justify-center group-hover:bg-gold transition-colors"
                >
                  <ArrowRight className="w-5 h-5 text-gold group-hover:text-black" />
                </button>
              </div>
            </div>
          ))}
        </div>

        {/* Pagination Dots */}
        <div className="flex justify-center gap-2 mt-8">
          <div className="w-3 h-3 rounded-full bg-gold" />
          <div className="w-3 h-3 rounded-full bg-white/30" />
        </div>
      </div>
    </section>
  );
}

cta is this
"use client";

export default function CTA() {
  return (
    <section id="contact" className="py-24 bg-dark-200">
      <div className="container mx-auto px-4 lg:px-8">
        <div className="text-center">
          <span className="text-gold text-sm tracking-[0.3em] uppercase mb-4 block">
            RENT YOUR CAR
          </span>
          <h2 className="text-3xl md:text-4xl lg:text-5xl font-bold text-white mb-4">
            Interested in Renting?
          </h2>
          <p className="text-gray-400 mb-8">
            Don't hesitate and send us a message.
          </p>
          <div className="flex flex-wrap justify-center gap-4">
            <button
              type="button"
              className="btn-gold px-8 py-4 rounded-full font-medium"
            >
              WhatsApp
            </button>
            <button
              type="button"
              className="bg-white/10 backdrop-blur-sm text-white px-8 py-4 rounded-full font-medium hover:bg-white/20 transition-all"
            >
              Rent Now
            </button>
          </div>
        </div>
      </div>
    </section>
  );
}
fotter is this
"use client";

import Link from "next/link";
import { Phone, Mail, MapPin, Send } from "lucide-react";

const quickLinks = [
  { name: "About", href: "#about" },
  { name: "Cars", href: "#cars" },
  { name: "Car Types", href: "#" },
  { name: "Team", href: "#" },
  { name: "Contact", href: "#contact" },
];

const socialLinks = [
  { name: "WhatsApp", icon: "wa" },
  { name: "Facebook", icon: "fb" },
  { name: "YouTube", icon: "yt" },
];

export default function Footer() {
  return (
    <footer className="bg-dark pt-24 pb-8">
      <div className="container mx-auto px-4 lg:px-8">
        {/* Contact Info Cards */}
        <div className="grid md:grid-cols-3 gap-6 mb-16">
          <div className="flex items-center gap-4 bg-dark-200 rounded-2xl p-6">
            <div className="w-14 h-14 rounded-full bg-gold flex items-center justify-center flex-shrink-0">
              <Phone className="w-6 h-6 text-black" />
            </div>
            <div>
              <h4 className="text-white font-semibold">Call us</h4>
              <p className="text-gray-400">+971 52-333-4444</p>
            </div>
          </div>
          <div className="flex items-center gap-4 bg-dark-200 rounded-2xl p-6">
            <div className="w-14 h-14 rounded-full bg-gold flex items-center justify-center flex-shrink-0">
              <Mail className="w-6 h-6 text-black" />
            </div>
            <div>
              <h4 className="text-white font-semibold">Write to us</h4>
              <p className="text-gray-400">info@renax.com</p>
            </div>
          </div>
          <div className="flex items-center gap-4 bg-dark-200 rounded-2xl p-6">
            <div className="w-14 h-14 rounded-full bg-gold flex items-center justify-center flex-shrink-0">
              <MapPin className="w-6 h-6 text-black" />
            </div>
            <div>
              <h4 className="text-white font-semibold">Address</h4>
              <p className="text-gray-400">Dubai, Water Tower, Office 123</p>
            </div>
          </div>
        </div>

        {/* Footer Content */}
        <div className="grid md:grid-cols-4 gap-12 mb-16">
          {/* Brand */}
          <div>
            <Link href="/" className="flex items-center mb-6">
              <span className="text-2xl font-bold tracking-wider">
                <span className="text-white">REN</span>
                <span className="text-gold">AX</span>
              </span>
            </Link>
            <p className="text-gray-400 text-sm leading-relaxed mb-6">
              Rent a car imperdiet sapien porttito the bibenum ellentesue the
              commodo erat nesuen.
            </p>
            <div className="flex gap-3">
              {socialLinks.map((social) => (
                <button
                  type="button"
                  key={social.name}
                  className="w-12 h-12 rounded-full border border-gray-700 flex items-center justify-center hover:border-gold hover:bg-gold group transition-colors"
                >
                  <span className="text-gray-400 group-hover:text-black text-sm">
                    {social.icon}
                  </span>
                </button>
              ))}
            </div>
          </div>

          {/* Quick Links */}
          <div>
            <h3 className="text-white text-xl font-semibold mb-6">Quick Links</h3>
            <ul className="space-y-4">
              {quickLinks.map((link) => (
                <li key={link.name}>
                  <Link
                    href={link.href}
                    className="text-gray-400 hover:text-gold transition-colors flex items-center gap-2"
                  >
                    <span className="w-2 h-2 rounded-full bg-gold" />
                    {link.name}
                  </Link>
                </li>
              ))}
            </ul>
          </div>

          {/* Subscribe */}
          <div className="md:col-span-2">
            <h3 className="text-white text-xl font-semibold mb-6">Subscribe</h3>
            <p className="text-gray-400 text-sm mb-6">
              Want to be notified about our services. Just sign up and we'll send
              you a notification by email.
            </p>
            <div className="flex gap-2">
              <input
                type="email"
                placeholder="Email Address"
                className="flex-1 bg-dark-200 border border-gray-700 rounded-full px-6 py-3 text-white placeholder:text-gray-500 focus:outline-none focus:border-gold"
              />
              <button
                type="button"
                className="w-12 h-12 rounded-full bg-gold flex items-center justify-center hover:bg-gold-light transition-colors"
              >
                <Send className="w-5 h-5 text-black" />
              </button>
            </div>
          </div>
        </div>

        {/* Copyright */}
        <div className="border-t border-gray-800 pt-8">
          <p className="text-gray-500 text-sm text-center">
            ©2025{" "}
            <Link href="/" className="text-gold hover:underline">
              DuruThemes
            </Link>
            . All rights reserved.
          </p>
        </div>
      </div>
    </footer>
  );
}
header is this

"use client";

import { useState } from "react";
import Link from "next/link";
import { ChevronDown, Phone, Menu, X } from "lucide-react";

const navItems = [
  {
    name: "Home",
    href: "#",
    hasDropdown: true,
  },
  { name: "About", href: "#about" },
  {
    name: "Services",
    href: "#services",
    hasDropdown: true,
  },
  {
    name: "Cars",
    href: "#cars",
    hasDropdown: true,
  },
  {
    name: "Pages",
    href: "#",
    hasDropdown: true,
  },
  {
    name: "Blog",
    href: "#blog",
    hasDropdown: true,
  },
  { name: "Contact", href: "#contact" },
];

export default function Header() {
  const [mobileMenuOpen, setMobileMenuOpen] = useState(false);

  return (
    <header className="fixed top-0 left-0 right-0 z-50 bg-dark-100/95 backdrop-blur-sm">
      <div className="container mx-auto px-4 lg:px-8">
        <div className="flex items-center justify-between h-20">
          {/* Logo */}
          <Link href="/" className="flex items-center">
            <span className="text-2xl font-bold tracking-wider">
              <span className="text-white">REN</span>
              <span className="text-gold">AX</span>
            </span>
          </Link>

          {/* Desktop Navigation */}
          <nav className="hidden lg:flex items-center gap-8">
            {navItems.map((item) => (
              <div key={item.name} className="relative group">
                <Link
                  href={item.href}
                  className={`flex items-center gap-1 text-sm font-medium transition-colors hover:text-gold ${
                    item.name === "Home" ? "text-gold" : "text-white"
                  }`}
                >
                  {item.name}
                  {item.hasDropdown && <ChevronDown className="w-3 h-3" />}
                </Link>
              </div>
            ))}
          </nav>

          {/* Phone Number */}
          <div className="hidden lg:flex items-center gap-3">
            <div className="w-12 h-12 rounded-full border border-gray-600 flex items-center justify-center">
              <Phone className="w-5 h-5 text-white" />
            </div>
            <div>
              <p className="text-xs text-gray-400">Need help?</p>
              <p className="text-white font-semibold">855 100 4444</p>
            </div>
          </div>

          {/* Mobile Menu Button */}
          <button
            type="button"
            className="lg:hidden text-white"
            onClick={() => setMobileMenuOpen(!mobileMenuOpen)}
          >
            {mobileMenuOpen ? (
              <X className="w-6 h-6" />
            ) : (
              <Menu className="w-6 h-6" />
            )}
          </button>
        </div>

        {/* Mobile Menu */}
        {mobileMenuOpen && (
          <div className="lg:hidden py-4 border-t border-gray-800">
            <nav className="flex flex-col gap-4">
              {navItems.map((item) => (
                <Link
                  key={item.name}
                  href={item.href}
                  className={`text-sm font-medium ${
                    item.name === "Home" ? "text-gold" : "text-white"
                  }`}
                  onClick={() => setMobileMenuOpen(false)}
                >
                  {item.name}
                </Link>
              ))}
            </nav>
            <div className="flex items-center gap-3 mt-4 pt-4 border-t border-gray-800">
              <div className="w-10 h-10 rounded-full border border-gray-600 flex items-center justify-center">
                <Phone className="w-4 h-4 text-white" />
              </div>
              <div>
                <p className="text-xs text-gray-400">Need help?</p>
                <p className="text-white font-semibold">855 100 4444</p>
              </div>
            </div>
          </div>
        )}
      </div>
    </header>
  );
}
hero is this
"use client";

import { useState, useEffect, useCallback } from "react";
import { ChevronRight } from "lucide-react";

const cars = [
  {
    id: 1,
    category: "Economy",
    name: "Bugatti Mistral W16",
    price: 750,
    image: "https://ext.same-assets.com/827312978/3401952982.jpeg",
    specs: {
      doors: 2,
      passengers: 4,
      transmission: "Auto",
      luggage: "1 Bag",
      age: 25,
    },
  },
  {
    id: 2,
    category: "Economy",
    name: "Bentley Bentayga",
    price: 600,
    image: "https://ext.same-assets.com/827312978/1727984465.jpeg",
    specs: {
      doors: 4,
      passengers: 5,
      transmission: "Auto",
      luggage: "2 Bags",
      age: 25,
    },
  },
  {
    id: 3,
    category: "Economy",
    name: "Rolls Royce Cullinan",
    price: 900,
    image: "https://ext.same-assets.com/827312978/2437275319.jpeg",
    specs: {
      doors: 4,
      passengers: 5,
      transmission: "Auto",
      luggage: "2 Bags",
      age: 25,
    },
  },
];

export default function Hero() {
  const [currentSlide, setCurrentSlide] = useState(0);
  const [mounted, setMounted] = useState(false);

  useEffect(() => {
    setMounted(true);
  }, []);

  useEffect(() => {
    if (!mounted) return;
    const timer = setInterval(() => {
      setCurrentSlide((prev) => (prev + 1) % cars.length);
    }, 5000);
    return () => clearInterval(timer);
  }, [mounted]);

  const currentCar = cars[currentSlide];

  return (
    <section className="relative min-h-screen bg-dark-100 pt-20 overflow-hidden">
      {/* Background Image */}
      <div className="absolute inset-0">
        <div
          className="absolute inset-0 bg-cover bg-center transition-all duration-700"
          style={{ backgroundImage: `url(${currentCar.image})` }}
        />
        <div className="absolute inset-0 bg-gradient-to-r from-black/80 via-black/50 to-transparent" />
      </div>

      <div className="relative container mx-auto px-4 lg:px-8 h-[calc(100vh-80px)] flex items-center">
        <div className="grid lg:grid-cols-2 gap-8 items-center w-full">
          {/* Left Content */}
          <div className="animate-fade-in">
            <div className="flex items-center gap-2 mb-4">
              <span className="text-gold text-lg">★</span>
              <span className="text-gold text-sm tracking-[0.3em] uppercase">
                {currentCar.category}
              </span>
            </div>
            <h1 className="text-4xl md:text-5xl lg:text-6xl font-bold text-white mb-6">
              {currentCar.name}
            </h1>
            <div className="flex items-baseline gap-2 mb-8">
              <p className="text-gray-300">Reserve now and get the best offer</p>
              <span className="text-gold text-3xl font-bold">${currentCar.price}</span>
              <span className="text-gray-400">/ DAY</span>
            </div>
            <div className="flex flex-wrap gap-4">
              <button type="button" className="btn-gold px-8 py-4 rounded-full flex items-center gap-2">
                View Details
                <ChevronRight className="w-4 h-4" />
              </button>
              <button type="button" className="bg-white/10 backdrop-blur-sm text-white px-8 py-4 rounded-full flex items-center gap-2 hover:bg-white/20 transition-all">
                Rent Now
                <ChevronRight className="w-4 h-4" />
              </button>
            </div>
          </div>

          {/* Right - Specs Card */}
          <div className="hidden lg:flex justify-end">
            <div className="bg-dark-200/80 backdrop-blur-sm rounded-2xl p-8 w-80">
              <div className="space-y-6">
                <div className="flex items-center justify-between border-b border-gray-700 pb-4">
                  <div className="flex items-center gap-3">
                    <div className="w-8 h-8 rounded bg-gold/20 flex items-center justify-center">
                      <span className="text-gold text-xs">🚗</span>
                    </div>
                    <span className="text-gray-400">Doors</span>
                  </div>
                  <span className="text-white font-semibold">{currentCar.specs.doors}</span>
                </div>
                <div className="flex items-center justify-between border-b border-gray-700 pb-4">
                  <div className="flex items-center gap-3">
                    <div className="w-8 h-8 rounded bg-gold/20 flex items-center justify-center">
                      <span className="text-gold text-xs">👥</span>
                    </div>
                    <span className="text-gray-400">Passengers</span>
                  </div>
                  <span className="text-white font-semibold">{currentCar.specs.passengers}</span>
                </div>
                <div className="flex items-center justify-between border-b border-gray-700 pb-4">
                  <div className="flex items-center gap-3">
                    <div className="w-8 h-8 rounded bg-gold/20 flex items-center justify-center">
                      <span className="text-gold text-xs">⚙️</span>
                    </div>
                    <span className="text-gray-400">Transmission</span>
                  </div>
                  <span className="text-white font-semibold">{currentCar.specs.transmission}</span>
                </div>
                <div className="flex items-center justify-between border-b border-gray-700 pb-4">
                  <div className="flex items-center gap-3">
                    <div className="w-8 h-8 rounded bg-gold/20 flex items-center justify-center">
                      <span className="text-gold text-xs">🧳</span>
                    </div>
                    <span className="text-gray-400">Luggage</span>
                  </div>
                  <span className="text-white font-semibold">{currentCar.specs.luggage}</span>
                </div>
                <div className="flex items-center justify-between">
                  <div className="flex items-center gap-3">
                    <div className="w-8 h-8 rounded bg-gold/20 flex items-center justify-center">
                      <span className="text-gold text-xs">📋</span>
                    </div>
                    <span className="text-gray-400">Age</span>
                  </div>
                  <span className="text-white font-semibold">{currentCar.specs.age}</span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      {/* Slide Indicators */}
      <div className="absolute bottom-8 left-1/2 -translate-x-1/2 flex gap-2">
        {cars.map((_, index) => (
          <button
            type="button"
            key={`slide-${cars[index].id}`}
            onClick={() => setCurrentSlide(index)}
            className={`w-3 h-3 rounded-full transition-all ${
              index === currentSlide ? "bg-gold" : "bg-white/50"
            }`}
          />
        ))}
      </div>
    </section>
  );
}

process is this
"use client";

import { Car, MessageCircle, Key, Info } from "lucide-react";

const steps = [
  {
    id: 1,
    number: "01",
    title: "Choose A Car",
    description: "View our range of cars, find your perfect car for the coming days.",
    icon: Car,
  },
  {
    id: 2,
    number: "02",
    title: "Come In Contact",
    description: "Our advisor team is ready to help you with the booking process or any questions.",
    icon: MessageCircle,
  },
  {
    id: 3,
    number: "03",
    title: "Enjoy Driving",
    description: "Receive the key and enjoy your car. We treat all our cars with respect.",
    icon: Key,
  },
];

export default function Process() {
  return (
    <section className="py-24 bg-dark-100">
      {/* Section Divider */}
      <div className="section-divider mb-16" />

      <div className="container mx-auto px-4 lg:px-8">
        {/* Section Header */}
        <div className="text-center mb-16">
          <span className="text-gold text-sm tracking-[0.3em] uppercase mb-4 block">
            STEPS
          </span>
          <h2 className="text-3xl md:text-4xl lg:text-5xl font-bold">
            <span className="text-white">Car Rental </span>
            <span className="text-gold">Process</span>
          </h2>
        </div>

        {/* Steps Grid */}
        <div className="grid md:grid-cols-3 gap-8 mb-12">
          {steps.map((step) => (
            <div
              key={step.id}
              className="bg-dark-200 rounded-2xl p-8 relative card-hover"
            >
              <h3 className="text-xl font-semibold text-white mb-3">{step.title}</h3>
              <p className="text-gray-400 text-sm leading-relaxed mb-16">
                {step.description}
              </p>
              <div className="absolute bottom-8 left-8 w-12 h-12 rounded-full border border-gold/30 flex items-center justify-center">
                <span className="text-gold text-sm font-semibold">{step.number}.</span>
              </div>
            </div>
          ))}
        </div>

        {/* Help Note */}
        <div className="flex items-center justify-center gap-3 text-gray-400">
          <Info className="w-5 h-5 text-gold" />
          <p>If you've never rented a car before, we'll guide you through the process.</p>
        </div>
      </div>
    </section>
  );
}
service is this
"use client";

import Image from "next/image";
import { ArrowRight } from "lucide-react";

const services = [
  {
    id: 1,
    number: "01",
    title: "Corporate Car Rental",
    image: "https://ext.same-assets.com/827312978/1306870332.jpeg",
  },
  {
    id: 2,
    number: "02",
    title: "Car Rental with Driver",
    image: "https://ext.same-assets.com/827312978/2738082989.jpeg",
  },
  {
    id: 3,
    number: "03",
    title: "Airport Transfer",
    image: "https://ext.same-assets.com/827312978/121554982.jpeg",
  },
];

export default function Services() {
  return (
    <section id="services" className="py-24 bg-dark">
      <div className="container mx-auto px-4 lg:px-8">
        {/* Section Header */}
        <div className="text-center mb-16">
          <span className="text-gold text-sm tracking-[0.3em] uppercase mb-4 block">
            WHAT WE DO
          </span>
          <h2 className="text-3xl md:text-4xl lg:text-5xl font-bold">
            <span className="text-white">Our </span>
            <span className="text-gold">Services</span>
          </h2>
        </div>

        {/* Services Grid */}
        <div className="grid md:grid-cols-3 gap-6">
          {services.map((service) => (
            <div
              key={service.id}
              className="group relative rounded-2xl overflow-hidden h-80 card-hover"
            >
              <Image
                src={service.image}
                alt={service.title}
                fill
                className="object-cover transition-transform duration-500 group-hover:scale-110"
              />
              <div className="absolute inset-0 bg-gradient-to-t from-black/80 to-transparent" />
              <div className="absolute bottom-6 left-6 right-6">
                <div className="flex items-end justify-between">
                  <div>
                    <h3 className="text-xl font-semibold text-white">{service.title}</h3>
                  </div>
                  <div className="w-12 h-12 rounded-full border border-gold flex items-center justify-center group-hover:bg-gold transition-colors">
                    <span className="text-gold text-sm group-hover:text-black">{service.number}</span>
                  </div>
                </div>
              </div>
            </div>
          ))}
        </div>

        {/* Pagination Dots */}
        <div className="flex justify-center gap-2 mt-8">
          <div className="w-3 h-3 rounded-full bg-gold" />
          <div className="w-3 h-3 rounded-full bg-white/30" />
        </div>
      </div>
    </section>
  );
}

testimonials is this
"use client";

import Image from "next/image";
import { Star, Quote } from "lucide-react";

const testimonials = [
  {
    id: 1,
    name: "Olivia Brown",
    role: "Customer",
    content:
      "Lorem posuere in miss drana en the nisan semere sceriun amiss etiam ornare in the miss drana is lorem fermen nunta urnase mauris in the interdum.",
    avatar: "https://ext.same-assets.com/827312978/925488135.jpeg",
    rating: 5,
  },
  {
    id: 2,
    name: "Emily Martin",
    role: "Customer",
    content:
      "Lorem posuere in miss drana en the nisan semere sceriun amiss etiam ornare in the miss drana is lorem fermen nunta urnase mauris in the interdum.",
    avatar: "https://ext.same-assets.com/827312978/2244814234.jpeg",
    rating: 5,
  },
  {
    id: 3,
    name: "Dan Martin",
    role: "Customer",
    content:
      "Lorem posuere in miss drana en the nisan semere sceriun amiss etiam ornare in the miss drana is lorem fermen nunta urnase mauris in the interdum.",
    avatar: "https://ext.same-assets.com/827312978/2266421130.jpeg",
    rating: 5,
  },
];

export default function Testimonials() {
  return (
    <section className="py-24 bg-dark">
      <div className="container mx-auto px-4 lg:px-8">
        {/* Section Header */}
        <div className="text-center mb-16">
          <span className="text-gold text-sm tracking-[0.3em] uppercase mb-4 block">
            TESTIMONIALS
          </span>
          <h2 className="text-3xl md:text-4xl lg:text-5xl font-bold text-white">
            What Clients Say
          </h2>
        </div>

        {/* Testimonials Grid */}
        <div className="grid md:grid-cols-3 gap-6">
          {testimonials.map((testimonial) => (
            <div
              key={testimonial.id}
              className="bg-dark-200 rounded-2xl p-8 card-hover"
            >
              {/* Rating and Quote */}
              <div className="flex items-start justify-between mb-6">
                <div className="text-gold text-5xl font-serif">"</div>
                <div className="flex gap-1">
                  {[...Array(testimonial.rating)].map((_, i) => (
                    <Star
                      key={`star-${testimonial.id}-${i}`}
                      className="w-4 h-4 text-gold fill-gold"
                    />
                  ))}
                </div>
              </div>

              {/* Content */}
              <p className="text-gray-400 text-sm leading-relaxed mb-8">
                {testimonial.content}
              </p>

              {/* Author */}
              <div className="flex items-center gap-4">
                <div className="w-14 h-14 rounded-full overflow-hidden">
                  <Image
                    src={testimonial.avatar}
                    alt={testimonial.name}
                    width={56}
                    height={56}
                    className="w-full h-full object-cover"
                  />
                </div>
                <div>
                  <h4 className="text-white font-semibold">{testimonial.name}</h4>
                  <p className="text-gray-400 text-sm">{testimonial.role}</p>
                </div>
              </div>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}
video is this
"use client";

import { Play } from "lucide-react";

export default function VideoSection() {
  return (
    <section className="py-24 bg-dark-200">
      <div className="container mx-auto px-4 lg:px-8">
        {/* Section Header */}
        <div className="text-center mb-12">
          <span className="text-gold text-sm tracking-[0.3em] uppercase mb-4 block">
            EXPLORE
          </span>
          <h2 className="text-3xl md:text-4xl lg:text-5xl font-bold">
            <span className="text-white">Car </span>
            <span className="text-gold">Promo </span>
            <span className="text-white">Video</span>
          </h2>
        </div>

        {/* Video Play Button */}
        <div className="flex justify-center">
          <a
            href="https://youtu.be/1LxcTt1adfY"
            target="_blank"
            rel="noopener noreferrer"
            className="w-20 h-20 bg-transparent border-2 border-white/30 rounded-full flex items-center justify-center hover:border-gold hover:bg-gold group transition-all duration-300"
          >
            <Play className="w-8 h-8 text-white group-hover:text-black fill-white group-hover:fill-black transition-colors" />
          </a>
        </div>
      </div>
    </section>
  );
}

layout.tsx 
import type { Metadata } from "next";
import { Outfit } from "next/font/google";
import "./globals.css";

const outfit = Outfit({
  variable: "--font-outfit",
  subsets: ["latin"],
  weight: ["300", "400", "500", "600", "700", "800"],
});

export const metadata: Metadata = {
  title: "RENAX - Luxury Car Rental",
  description: "Premium luxury car rental service. Rent sports cars, luxury vehicles, and SUVs.",
};

export default function RootLayout({
  children,
}: Readonly<{
  children: React.ReactNode;
}>) {
  return (
    <html lang="en" className="dark">
      <body className={`${outfit.variable} font-sans antialiased`} suppressHydrationWarning>
        {children}
      </body>
    </html>
  );
}
 page.tsx is this
 import Header from "@/components/Header";
import Hero from "@/components/Hero";
import About from "@/components/About";
import Services from "@/components/Services";
import BookingForm from "@/components/BookingForm";
import CarFleet from "@/components/CarFleet";
import CarTypes from "@/components/CarTypes";
import Process from "@/components/Process";
import VideoSection from "@/components/VideoSection";
import Testimonials from "@/components/Testimonials";
import Blog from "@/components/Blog";
import CTA from "@/components/CTA";
import BrandLogos from "@/components/BrandLogos";
import Footer from "@/components/Footer";

export default function Home() {
  return (
    <main className="min-h-screen bg-dark">
      <Header />
      <Hero />
      <About />
      <Services />
      <BookingForm />
      <CarFleet />
      <CarTypes />
      <Process />
      <VideoSection />
      <Testimonials />
      <Blog />
      <CTA />
      <BrandLogos />
      <Footer />
    </main>
  );
}
glocal.css 
@tailwind base;
@tailwind components;
@tailwind utilities;

:root {
  --background: 0 0% 7%;
  --foreground: 0 0% 100%;
  --card: 0 0% 10%;
  --card-foreground: 0 0% 100%;
  --popover: 0 0% 10%;
  --popover-foreground: 0 0% 100%;
  --primary: 40 70% 55%;
  --primary-foreground: 0 0% 0%;
  --secondary: 0 0% 15%;
  --secondary-foreground: 0 0% 100%;
  --muted: 0 0% 20%;
  --muted-foreground: 0 0% 65%;
  --accent: 40 70% 55%;
  --accent-foreground: 0 0% 0%;
  --destructive: 0 62.8% 30.6%;
  --destructive-foreground: 0 0% 100%;
  --border: 0 0% 20%;
  --input: 0 0% 20%;
  --ring: 40 70% 55%;
  --radius: 0.5rem;
}

* {
  border-color: hsl(var(--border));
}

body {
  background: hsl(var(--background));
  color: hsl(var(--foreground));
  font-family: var(--font-outfit), sans-serif;
}

html {
  scroll-behavior: smooth;
}

/* Custom scrollbar */
::-webkit-scrollbar {
  width: 8px;
}

::-webkit-scrollbar-track {
  background: #1a1a1a;
}

::-webkit-scrollbar-thumb {
  background: #c9a227;
  border-radius: 4px;
}

::-webkit-scrollbar-thumb:hover {
  background: #d4af37;
}

/* Gold accent color */
.text-gold {
  color: #c9a227;
}

.bg-gold {
  background-color: #c9a227;
}

.border-gold {
  border-color: #c9a227;
}

/* Animations */
@keyframes fadeIn {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateX(-30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

.animate-fade-in {
  animation: fadeIn 0.6s ease-out forwards;
}

.animate-slide-in {
  animation: slideIn 0.6s ease-out forwards;
}

/* Swiper customization */
.swiper-pagination-bullet {
  background: #fff !important;
  opacity: 0.5 !important;
}

.swiper-pagination-bullet-active {
  background: #c9a227 !important;
  opacity: 1 !important;
}

/* Section divider */
.section-divider {
  width: 3px;
  height: 60px;
  background: linear-gradient(to bottom, transparent, #c9a227, transparent);
  margin: 0 auto;
}

/* Card hover effects */
.card-hover {
  transition: all 0.3s ease;
}

.card-hover:hover {
  transform: translateY(-5px);
}

/* Button styles */
.btn-gold {
  background: transparent;
  border: 1px solid #c9a227;
  color: #c9a227;
  transition: all 0.3s ease;
}

.btn-gold:hover {
  background: #c9a227;
  color: #000;
}

.btn-gold-filled {
  background: #c9a227;
  color: #000;
  transition: all 0.3s ease;
}

.btn-gold-filled:hover {
  background: #d4af37;
}

/* Gradient overlays */
.gradient-overlay {
  background: linear-gradient(to right, rgba(0, 0, 0, 0.8), transparent);
}

/* Quote icon styling */
.quote-icon {
  color: #c9a227;
  font-size: 3rem;
  line-height: 1;
}

/* Input styling */
input, select {
  background: transparent !important;
}

/* Hide scrollbar for carousels */
.hide-scrollbar::-webkit-scrollbar {
  display: none;
}

.hide-scrollbar {
  -ms-overflow-style: none;
  scrollbar-width: none;
}

