import { motion } from "framer-motion";
import { Button } from "@/components/ui/button";
import { Card, CardContent } from "@/components/ui/card";
import { BookOpen, Users, Award } from "lucide-react";

export default function PrajitaEducationAcademy() {
  return (
    <div className="min-h-screen bg-gradient-to-br from-blue-50 to-indigo-100 text-gray-800">
      {/* Header */}
      <header className="flex justify-between items-center px-8 py-4 bg-white shadow-md sticky top-0 z-50">
        <h1 className="text-2xl font-bold text-indigo-600">Prajita Education Academy</h1>
        <nav className="space-x-6">
          <a href="#about" className="hover:text-indigo-600 font-medium">About</a>
          <a href="#programs" className="hover:text-indigo-600 font-medium">Programs</a>
          <a href="#achievements" className="hover:text-indigo-600 font-medium">Achievements</a>
          <a href="#contact" className="hover:text-indigo-600 font-medium">Contact</a>
        </nav>
      </header>

      {/* Hero Section */}
      <section className="flex flex-col items-center justify-center text-center py-24 px-6">
        <motion.h2 
          initial={{ opacity: 0, y: 20 }} 
          animate={{ opacity: 1, y: 0 }} 
          transition={{ duration: 0.8 }}
          className="text-4xl md:text-6xl font-extrabold text-indigo-700"
        >
          "Shaping Bright Futures with Knowledge & Values"
        </motion.h2>
        <p className="mt-6 max-w-2xl text-lg text-gray-600">
          At Prajita Education Academy, we nurture students with holistic learning,
          discipline, and creativity for tomorrow’s leaders.
        </p>
        <Button className="mt-8 bg-indigo-600 text-white px-6 py-3 rounded-2xl shadow-lg hover:bg-indigo-700">
          Explore Programs
        </Button>
      </section>

      {/* About */}
      <section id="about" className="py-16 px-8 bg-white">
        <div className="max-w-5xl mx-auto grid md:grid-cols-2 gap-12 items-center">
          <img src="https://source.unsplash.com/600x400/?school,classroom" alt="About Us" className="rounded-2xl shadow-xl" />
          <div>
            <h3 className="text-3xl font-bold text-indigo-700 mb-4">About Us</h3>
            <p className="text-gray-600 leading-relaxed">
              Established with a mission to empower young minds, Prajita Education Academy offers modern learning facilities, experienced faculty, and a nurturing environment to help students excel in academics and extracurricular activities.
            </p>
          </div>
        </div>
      </section>

      {/* Programs */}
      <section id="programs" className="py-20 px-8 bg-gradient-to-r from-indigo-50 to-blue-100">
        <h3 className="text-3xl font-bold text-center text-indigo-700 mb-12">Our Programs</h3>
        <div className="grid md:grid-cols-3 gap-8 max-w-6xl mx-auto">
          <Card className="rounded-2xl shadow-md hover:shadow-xl transition">
            <CardContent className="p-6 text-center">
              <BookOpen className="w-12 h-12 mx-auto text-indigo-600" />
              <h4 className="text-xl font-semibold mt-4">Academics</h4>
              <p className="text-gray-600 mt-2">Comprehensive curriculum from Grade 1 to 10 focusing on both excellence and creativity.</p>
            </CardContent>
          </Card>

          <Card className="rounded-2xl shadow-md hover:shadow-xl transition">
            <CardContent className="p-6 text-center">
              <Users className="w-12 h-12 mx-auto text-indigo-600" />
              <h4 className="text-xl font-semibold mt-4">Extracurriculars</h4>
              <p className="text-gray-600 mt-2">Sports, arts, music, and debate platforms to enhance all-round development.</p>
            </CardContent>
          </Card>

          <Card className="rounded-2xl shadow-md hover:shadow-xl transition">
            <CardContent className="p-6 text-center">
              <Award className="w-12 h-12 mx-auto text-indigo-600" />
              <h4 className="text-xl font-semibold mt-4">Competitions</h4>
              <p className="text-gray-600 mt-2">Regular ECA & national-level competitions to boost confidence & leadership.</p>
            </CardContent>
          </Card>
        </div>
      </section>

      {/* Achievements */}
      <section id="achievements" className="py-20 px-8 bg-white">
        <h3 className="text-3xl font-bold text-center text-indigo-700 mb-12">Achievements</h3>
        <div className="max-w-4xl mx-auto text-center text-gray-600">
          <p>🏆 Our students have excelled in national Olympiads, ECA competitions, and achieved remarkable academic results consistently.</p>
        </div>
      </section>

      {/* Contact */}
      <section id="contact" className="py-20 px-8 bg-gradient-to-r from-blue-100 to-indigo-50">
        <h3 className="text-3xl font-bold text-center text-indigo-700 mb-12">Contact Us</h3>
        <div className="max-w-3xl mx-auto bg-white shadow-lg rounded-2xl p-8">
          <form className="grid gap-6">
            <input type="text" placeholder="Your Name" className="border rounded-xl px-4 py-3 w-full focus:ring-2 focus:ring-indigo-500" />
            <input type="email" placeholder="Your Email" className="border rounded-xl px-4 py-3 w-full focus:ring-2 focus:ring-indigo-500" />
            <textarea placeholder="Your Message" className="border rounded-xl px-4 py-3 w-full h-32 focus:ring-2 focus:ring-indigo-500"></textarea>
            <Button className="bg-indigo-600 text-white px-6 py-3 rounded-xl shadow hover:bg-indigo-700">Send Message</Button>
          </form>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-indigo-700 text-white py-6 text-center">
        <p>© {new Date().getFullYear()} Prajita Education Academy. All rights reserved.</p>
      </footer>
    </div>
  );
}
