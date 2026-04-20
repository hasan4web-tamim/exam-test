<script setup></script>
<template>
  <nav class="navbar">
    <div class="container nav-container">
      <div class="brand-logo">
        <img src="../assets/logo_affix.png" alt="img" />
      </div>
      <div class="menu-item">
        <ul>
          <li><a href="#">HOME</a></li>
          <li><a href="#">FEATURE</a></li>
          <li><a href="#">PRICING</a></li>
          <li><a href="#">PAGE</a></li>
        </ul>
        <button class="nav-btn">DOWNLOAD APP</button>
      </div>
      <span class="menu-icon">
        <svg
          xmlns="http://www.w3.org/2000/svg"
          width="60"
          height="60"
          fill="currentColor"
          class="bi bi-list"
          viewBox="0 0 16 16"
        >
          <path
            fill-rule="evenodd"
            d="M2.5 12a.5.5 0 0 1 .5-.5h10a.5.5 0 0 1 0 1H3a.5.5 0 0 1-.5-.5m0-4a.5.5 0 0 1 .5-.5h10a.5.5 0 0 1 0 1H3a.5.5 0 0 1-.5-.5m0-4a.5.5 0 0 1 .5-.5h10a.5.5 0 0 1 0 1H3a.5.5 0 0 1-.5-.5"
          />
        </svg>
      </span>
    </div>
  </nav>

  <!-- hero start -->
  <section class="hero">
    <div class="container hero-container">
      <div class="hero-left">
        <span>Suits best for any kind of startups and local business.</span>
        <h1>Conversion Landing Page</h1>
        <p>
          Quisque id tincidunt dui augue. Suspendisse non lorem vel diam
          consectetur posuere. Nam eu enim gravida risus vehicula posuere.
          Mauris vehicula tortor id  augue rutrum consequat ac eiusmod tempor
          massa.
        </p>
        <div class="hero-btn-group">
          <div class="btn1">Plans & Pricing</div>
          <div class="btn2">Learn More</div>
        </div>
      </div>
      <div class="hero-right">
        <div class="hero-form-section">
          <header class="hero-form-header">
            <h1>
              Get in Touch
            </h1>
            <p>Please complete the form & we will get back to you ASAP!</p>
          </header>
         <form class="hero-form">
           <input type="text"
          placeholder="Full Name">
          <input type="email"
          placeholder="Email Address*">
          <input type="number"
          placeholder="Phone Number">
          <textarea name="text-area" placeholder="Message*"></textarea>
          <button class="input-btn">Sign-up Now!</button>
           <span class="form-span">Privacy Policy  -  Terms & Conditions</span>
         </form>
        </div>
      </div>
    </div>
  </section>
</template>
