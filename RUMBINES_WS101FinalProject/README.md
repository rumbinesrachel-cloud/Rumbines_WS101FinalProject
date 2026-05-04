# Ai Co-Pilot Log

**Project Title:** Design and Development of a Dental Clinic Promotional Website for Maguad-Galon
Dental Clinic in San Jose de Buenavista Antique <br>

**Designer:** Rachel M. Rumbines BSIT-3B <br>

**Framework Used:** Tailwind CSS<br>

**Short Overview:** This project aims to design a promotional website for Maguad-Galon Dental Clinic in Brgy.
San Angel, San Jose Antique D & E Building. The website will provide important information about the clinic,
including its dental services, dentist profile, and dental health awareness. The target users are local residents and
individuals seeking dental care services in the area. The website will showcase the clinic’s services, facilities,
and contact information through a clean, organized, and user-friendly design to help patients easily learn about
the clinic. <br>



---

**1. Image Generation**<br>
**AI Tool Used:** Gemini  
**My Prompt:** "Create a series of realistic promotional images for a modern dental clinic website, including:  
- Treatment room with dental chair and equipment  
- Welcoming waiting area with modern furniture and clean design  
- Happy patient smiling after a dental check-up  
- Modern dental instruments neatly arranged on a sterile tray  
- Clinic exterior with clean architecture in daylight  
- Dentist examining patient in a dental chair  

**How I used it:** I generated all the visuals for the **Gallery Page** using this single combined prompt. Each image was placed into the gallery grid to showcase the clinic’s facilities, services, and patient experience. 

**My Prompt:**  
"Generate realistic promotional images for each dental service offered by the clinic, including:

- Modern dental clinic interior showing a dentist performing oral prophylaxis on a patient, bright lighting, professional setting, realistic photography style.  
- Dentist adjusting orthodontic braces on a smiling patient in a clean clinic environment, close-up view, realistic photography style.  
- Dental professional fitting dentures for a patient in a modern treatment room, clean instruments visible, realistic photography style.  
- Dentist preparing for oral surgery with sterile instruments in a bright, professional clinic environment, realistic photography style.  
- Child receiving fluoride treatment from a friendly dentist in a colorful, welcoming dental clinic, realistic photography style.  
- Dentist performing root canal therapy with modern equipment in a sterile, well-lit clinic, realistic photography style."  

**How I used it:**  
I generated six visuals, one for each service card (General Care, Orthodontics, Restorative, Oral Surgery, Pediatrics, Specialized). Each image was placed into the Services grid to visually represent the clinic’s offerings in a professional and engaging way.


**My Prompt:** "Professional portrait of a licensed female dentist in a white dental coat, standing in a bright and welcoming environment with greenery in the background. The image should convey warmth, trust, and professionalism, optimized for use on the About page of a dental clinic website."  
**How I used it:** The image was placed on the About Page to introduce Dr. Daisy May P. Maguad-Galon, highlighting her professionalism and patient-centered care.

---
**2. Styling Discovery**<br>
**AI Tool Used:** Copilot  
**My Prompt:** "How can I make my homepage background image look like glass using Tailwind CSS?"  
**How I used it:** I applied the suggested class ('absolute inset-0 bg-gray-900/60') to make it semi-transparent image.<br>

**My Prompt:** "How can I style feature cards with hover effects and responsive design using Tailwind CSS?"  
**How I used it:** I applied the suggested class="rounded-[2.5rem] shadow-sm hover:shadow-xl transition-all duration-500"
 
**My Prompt:** "I want the text and the cards, aside from the footer, to have animation fade-up."  
**How I used it:** Copilot showed me how to apply the `animate-fade-up` class with optional `[animation-delay:...]` to my text and card elements. I added this class to the hero text, service cards, and contact section paragraphs.

**AI Tool Used:** Gemini <br>
**My Prompt:** "How can i make that the back to top button will go top"<br>
**How I used it:** I implemented the suggested JavaScript `window.scrollTo` logic and the Tailwind transition classes (`opacity-100 translate-y-0`) to make the button appear only after scrolling down.

---
**3. Content Generation** <br>
**AI Tool Used:** Copilot <br>
**My Prompt:** "Give me professional Mission and Vision statements for a modern dental clinic website. <br>
**How I used it:** AI suggested this mission statement "To provide accessible, affordable, and quality dental care to the residents of San Jose de Buenavista, Antique, while promoting dental health awareness in the community" and vision statement "To be the most trusted dental clinic in Antique, known for exceptional patient care, modern dental practices, and a commitment to building healthier smiles." I placed them into the About Section of the homepage. This communicates the clinic’s values and long-term goals to patients.

**My Prompt:** Give me short taglines for a modern dental clinic website. <br>
**How I used it:** I chose the tagline Your Smile, Our Priority and used it for 'h1' text in my hero section

---
**4. Debugging a Layout Issue**<br>
**AI Tool Used:** Copilot  
**My Prompt:** "My homepage hero text is stuck on the right side. How can I move it to the left side of the picture and align using Tailwind CSS"  
**How I used it:** The AI explained that I needed to use `justify-end` on the flex container and `text-align:right` on the text block. This pushed the entire content to the right side of the hero section.

**My Prompt:** "How to fix the spacing of the footer contents. Here's my code: `<div class="container mx-auto px-4 sm:px-6 py-12 grid grid-cols-1 md:grid-cols-3">`"  
**How I used it:** Copilot suggested using Tailwind’s `gap-*` utility to control the spacing between grid items.

---
**5. Sample Website Creation**  
**AI Tool Used:** Lovable  
**My Prompt:** "Can you create a sample website for a dental clinic with home, about, services, gallery and contact page using the HTML, Javascript, and Tailwind as the framework?"  
**How I used it:** Lovable generated a clean, responsive HTML/Tailwind layout for a dental clinic website. The sample included a hero section with a welcoming tagline, service highlights, and a contact button. I adapted the structure to fit the Maguad‑Galon Dental Clinic project, using the AI’s code as a starting point and customizing the text, images, and colors to match the clinic’s branding.

