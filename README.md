# ritikayadav.github.io.
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Ritika Yadav | Finance Portfolio</title>

<style>
•⁠  ⁠{ box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: Arial, sans-serif;
  background: #f4f7fb;
  color: #26364a;
  line-height: 1.7;
}

header {
  background: #102b4e;
  color: white;
  padding: 20px 8%;
  display: flex;
  justify-content: space-between;
  align-items: center;
  flex-wrap: wrap;
}

header h2 { font-size: 21px; }

nav a {
  color: white;
  text-decoration: none;
  margin-left: 18px;
  font-size: 14px;
}

.hero {
  background: #102b4e;
  color: white;
  padding: 75px 8%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 40px;
  flex-wrap: wrap;
}

.hero-text { max-width: 600px; }

.hero h1 {
  font-size: 43px;
  margin-bottom: 12px;
}

.hero h3 {
  color: #a9c9ef;
  margin-bottom: 15px;
}

.hero p { color: #e0e9f5; }

.photo {
  width: 190px;
  height: 190px;
  border-radius: 50%;
  object-fit: cover;
  border: 5px solid white;
  background: #dce5ef;
}

.btn {
  display: inline-block;
  margin-top: 22px;
  padding: 11px 22px;
  background: white;
  color: #102b4e;
  border-radius: 6px;
  text-decoration: none;
  font-weight: bold;
}

section {
  padding: 55px 9%;
  scroll-margin-top: 20px;
}

section h2 {
  color: #102b4e;
  font-size: 27px;
  margin-bottom: 20px;
}

.card {
  background: white;
  padding: 23px;
  border-radius: 10px;
  margin-bottom: 17px;
  box-shadow: 0 3px 12px #102b4e12;
}

.card h3 { color: #173e69; }

.skills {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.skills span {
  background: #e1ebf7;
  color: #173e69;
  padding: 9px 16px;
  border-radius: 20px;
  font-size: 14px;
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
  gap: 18px;
}

footer {
  background: #102b4e;
  color: white;
  text-align: center;
  padding: 25px;
}

footer a { color: #c5dcf7; }

@media(max-width: 650px) {
  header { gap: 12px; }
  nav a { margin: 0 10px 0 0; }
  .hero h1 { font-size: 34px; }
  .photo { width: 150px; height: 150px; }
}
</style>
</head>

<body>

<header>
  <h2>Ritika Yadav</h2>
  <nav>
    <a href="#about">About</a>
    <a href="#education">Education</a>
    <a href="#experience">Experience</a>
    <a href="#projects">Projects</a>
    <a href="#contact">Contact</a>
  </nav>
</header>

<div class="hero">
  <div class="hero-text">
    <h3>MBA FINANCE STUDENT</h3>
    <h1>Hello, I'm Ritika Yadav</h1>
    <h3>Aspiring Investment Banking Professional</h3>
    <p>
      Interested in Investment Banking, Corporate Finance,
      Financial Analysis, Company Valuation and Financial Modelling.
      Passionate about learning and developing analytical skills.
    </p>
    <a class="btn" href="resume.pdf" target="_blank">
      View My Resume
    </a>
  </div>

  <img class="photo" src="ritika-photo.jpg"
       alt="Ritika Yadav professional photograph">
</div>

<section id="about">
  <h2>About Me</h2>
  <div class="card">
    I am an MBA student at Lovely Professional University,
    with a Bachelor of Commerce degree. I am interested in
    Investment Banking and Corporate Finance.

    My career goal is to work with a reputed financial
    organisation, strengthen my financial knowledge and
    develop skills in financial analysis, valuation and
    problem-solving.
  </div>
</section>

<section id="education">
  <h2>Education</h2>

  <div class="card">
    <h3>Master of Business Administration (MBA)</h3>
    <p>Lovely Professional University</p>
    <p>Specialisation: Finance</p>
  </div>

  <div class="card">
    <h3>Bachelor of Commerce (B.Com)</h3>
    <p>Lovely Professional University</p>
    <p>CGPA: 7.79</p>
  </div>
</section>

<section id="experience">
  <h2>Internship Experience</h2>
  <div class="card">
    <h3>The Times of India</h3>
    <p>Summer Internship – 2 Months</p>
    <p>
      Gained practical exposure to a professional working
      environment and developed communication, adaptability
      and teamwork skills.
    </p>
  </div>
</section>

<section id="skills">
  <h2>Skills & Areas of Learning</h2>
  <div class="card">
    <div class="skills">
      <span>MS Excel</span>
      <span>Teamwork</span>
      <span>Adaptability</span>
      <span>Financial Analysis</span>
      <span>Financial Modelling</span>
      <span>Company Valuation</span>
      <span>Investment Banking</span>
      <span>Power BI</span>
    </div>
    <p style="margin-top:15px;font-size:13px;color:#607080">
      Finance topics and tools listed here include learning
      areas and career interests, not necessarily completed
      professional certifications.
    </p>
  </div>
</section>

<section id="projects">
  <h2>Academic & Business Projects</h2>

  <div class="project-grid">
    <div class="card">
      <h3>HPCL Liquidity Analysis</h3>
      <p>
        Five-year working capital analysis of Hindustan
        Petroleum Corporation Limited, including debtors,
        inventory and liquidity concepts.
      </p>
    </div>

    <div class="card">
      <h3>ALORA – Jewellery Organizer</h3>
      <p>
        Product-based business project involving product
        development, pricing, sales and customer feedback.
      </p>
    </div>

    <div class="card">
      <h3>Financial Analysis</h3>
      <p>
        Developing knowledge of financial statements,
        working capital, financial ratios and company
        performance analysis.
      </p>
    </div>
  </div>
</section>

<section id="career">
  <h2>Career Objective</h2>
  <div class="card">
    To build a career in Investment Banking and Corporate
    Finance, with an interest in Mergers & Acquisitions,
    financial modelling, company valuation and financial
    analysis.
  </div>
</section>

<section id="contact">
  <h2>Contact Me</h2>
  <div class="card">
    <p><b>Name:</b> Ritika Yadav</p>
    <p><b>Location:</b> Rewari, Haryana, India</p>
    <p><b>Email:</b> Add your professional email address</p>
    <p><b>LinkedIn:</b>
      <a href="#" target="_blank">Add your LinkedIn profile</a>
    </p>
  </div>
</section>

<footer>
  <p>©️ 2026 Ritika Yadav | Finance Portfolio</p>
  <p>Designed for professional growth and opportunities.</p>
</footer>

</body>
</html>
