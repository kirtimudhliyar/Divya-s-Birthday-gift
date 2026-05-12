# Divya-s-Birthday-gift
import { motion, AnimatePresence } from "framer-motion";
import { Link } from "wouter";
import divya1 from "@/assets/divya-1.jpg";
import divya2 from "@/assets/divya-2.jpg";
import divya3 from "@/assets/divya-3.jpg";
import divya4 from "@/assets/divya-4.jpg";
import { useMusicContext } from "@/contexts/MusicContext";

const songs = [
  { title: "Haha, Hi", mood: "comfort song", videoId: "fkzLQ5MU-ic" },
  { title: "Gaslight", mood: "certified banger", videoId: "93yk6RoTc2Y" },
  { title: "Toxic", mood: "the one you hum on loop", videoId: "Mvaosumc4hU" },
];

export default function BirthdayPage() {
  const { activeSong, toggleSong } = useMusicContext();

  return (
    <div className="min-h-screen bg-background overflow-hidden relative pb-32">
      {/* Decorative Background Elements */}
      <div className="absolute top-[-10%] left-[-10%] w-[50%] h-[50%] rounded-full bg-primary/20 blur-[120px] pointer-events-none" />
      <div className="absolute bottom-[-10%] right-[-10%] w-[50%] h-[50%] rounded-full bg-secondary/30 blur-[120px] pointer-events-none" />

      <div className="max-w-3xl mx-auto px-6 pt-24 pb-12 relative z-10">

        {/* Header / Hero */}
        <motion.header
          initial={{ opacity: 0, y: 30 }}
          animate={{ opacity: 1, y: 0 }}
          transition={{ duration: 0.8, ease: "easeOut" }}
          className="text-center mb-24"
        >
          <motion.h1
            animate={{ scale: [1, 1.02, 1] }}
            transition={{ repeat: Infinity, duration: 2, ease: "easeInOut" }}
            className="font-serif text-6xl md:text-7xl lg:text-8xl font-bold tracking-tight mb-6 text-primary drop-shadow-sm"
          >
            Happy Birthday Divya 🎨✨
          </motion.h1>
          <p className="text-xl md:text-2xl text-muted-foreground font-medium leading-relaxed max-w-xl mx-auto">
            To the girl with paint-covered hands, great music taste, and chaotic topic switches 😭
          </p>
        </motion.header>

        {/* Sections */}
        <div className="space-y-16">

          {/* Section 1 */}
          <motion.section
            initial={{ opacity: 0, x: -30 }}
            whileInView={{ opacity: 1, x: 0 }}
            viewport={{ once: true, margin: "-100px" }}
            transition={{ duration: 0.6 }}
            className="bg-card/60 backdrop-blur-xl border border-border p-8 md:p-10 rounded-[2rem] shadow-xl rotate-[-1deg] hover:rotate-0 transition-transform duration-500"
          >
            <h2 className="font-serif text-3xl md:text-4xl font-bold mb-8 text-foreground flex items-center gap-3">
              <span className="text-4xl">🌸</span> Things I Like About You
            </h2>
            <ul className="space-y-4 text-lg md:text-xl text-card-foreground/90">
              <motion.li
                initial={{ opacity: 0 }} whileInView={{ opacity: 1 }} transition={{ delay: 0.2 }}
                className="flex gap-4 items-start"
              >
                <span className="text-primary mt-1">•</span> Your art genuinely feels comforting.
              </motion.li>
              <motion.li
                initial={{ opacity: 0 }} whileInView={{ opacity: 1 }} transition={{ delay: 0.4 }}
                className="flex gap-4 items-start"
              >
                <span className="text-primary mt-1">•</span> You can switch from anime to politics in 2 seconds.
              </motion.li>
              <motion.li
                initial={{ opacity: 0 }} whileInView={{ opacity: 1 }} transition={{ delay: 0.6 }}
                className="flex gap-4 items-start"
              >
                <span className="text-primary mt-1">•</span> You somehow made my first online friendship feel easy.
              </motion.li>
              <motion.li
                initial={{ opacity: 0 }} whileInView={{ opacity: 1 }} transition={{ delay: 0.8 }}
                className="flex gap-4 items-start"
