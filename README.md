# Jacob-Landing-Page
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mentorship Offer</title>
    <style>
        /* CSS Reset */
        *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
        html, body { overflow-x: hidden; }
        img, video, iframe { max-width: 100%; height: auto; display: block; }
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: #050505;
            color: #EAEAEA;
            line-height: 1.6;
            -webkit-font-smoothing: antialiased;
        }

        /* Layout & Container */
        .container {
            width: 100%;
            max-width: 800px;
            margin: 0 auto;
            padding: 40px 20px;
        }

        /* Typography */
        h1, h2, h3 {
            line-height: 1.2;
            margin-bottom: 1rem;
            font-weight: 700;
            color: #FFFFFF;
        }
        h1 { font-size: 2.5rem; }
        h2 { font-size: 2rem; border-left: 3px solid #00A3FF; padding-left: 15px; margin-top: 3rem; margin-bottom: 1.5rem; }
        p { 
            font-size: 1.1rem; 
            margin-bottom: 1.1rem; 
            max-width: 700px;
        }
        b, strong { font-weight: 700; color: #FFFFFF; }
        i, em { font-style: italic; color: #BDBDBD; }

        /* HERO Section */
        .hero { text-align: center; padding: 60px 20px; }
        .hero .preheader {
            font-size: 1rem;
            color: #00A3FF;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 1rem;
        }
        .hero h1 {
            font-size: 3rem;
            background: -webkit-linear-gradient(45deg, #FFFFFF, #BDBDBD);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .hero .subheader {
            font-size: 1.25rem;
            color: #BDBDBD;
            max-width: 650px;
            margin: 1rem auto 2rem auto;
        }
        .vsl-container {
            max-width: 700px;
            margin: 2rem auto;
            border: 2px solid #333;
            border-radius: 8px;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.5);
            background: #000 url('https://i.imgur.com/g8D2L7u.jpeg') center center/cover;
            cursor: pointer;
            position: relative;
            aspect-ratio: 16/9;
        }
        .vsl-play-button {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 80px;
            height: 80px;
            background-color: rgba(0, 163, 255, 0.9);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            transition: transform 0.2s ease, background-color 0.2s ease;
        }
        .vsl-play-button:hover {
            transform: translate(-50%, -50%) scale(1.1);
            background-color: rgba(0, 140, 220, 1);
        }
        .vsl-play-button svg {
            width: 30px;
            height: 30px;
            fill: #fff;
            margin-left: 5px;
        }

        /* CTA Button */
        .cta-button {
            display: inline-block;
            background-color: #00A3FF;
            color: #FFFFFF;
            font-size: 1.2rem;
            font-weight: 700;
            padding: 16px 32px;
            text-decoration: none;
            border-radius: 8px;
            margin-top: 1rem;
            transition: background-color 0.2s ease-out, transform 0.2s ease-out;
            box-shadow: 0 4px 15px rgba(0, 163, 255, 0.3);
        }
        .cta-button:hover {
            background-color: #0082cc;
            transform: translateY(-2px);
        }
        
        /* Section Styling */
        section { margin-bottom: 4rem; }
        .testimonial {
            border-left: 3px solid #444;
            padding-left: 20px;
            margin: 2rem 0;
            font-style: italic;
            color: #BDBDBD;
        }
        .testimonial p { font-size: 1.1rem; }
        .testimonial .author {
            display: block;
            margin-top: 10px;
            font-style: normal;
            font-weight: 600;
            color: #EAEAEA;
        }
        ul.benefits-list {
            list-style: none;
            padding: 0;
        }
        ul.benefits-list li {
            font-size: 1.1rem;
            padding-left: 35px;
            position: relative;
            margin-bottom: 1rem;
        }
        ul.benefits-list li::before {
            content: '✓';
            color: #00A3FF;
            position: absolute;
            left: 0;
            font-size: 1.5rem;
            font-weight: 900;
        }
        .offer-box {
            background-color: #111;
            border: 1px solid #333;
            padding: 2rem;
            border-radius: 8px;
            text-align: center;
        }
        .faq-item {
            border-bottom: 1px solid #333;
            padding-bottom: 1.5rem;
            margin-bottom: 1.5rem;
        }
        .faq-item:last-child {
            border-bottom: none;
            margin-bottom: 0;
        }
        .faq-question {
            font-size: 1.2rem;
            font-weight: 600;
            color: #FFFFFF;
            margin-bottom: 0.5rem;
        }
        .faq-answer {
            color: #BDBDBD;
        }

        /* Media Queries */
        @media (max-width: 768px) {
            h1 { font-size: 2rem; }
            .hero h1 { font-size: 2.2rem; }
            h2 { font-size: 1.75rem; }
            p { font-size: 1rem; }
            .container { padding: 20px 15px; }
            .vsl-play-button { width: 60px; height: 60px; }
            .vsl-play-button svg { width: 25px; height: 25px; }
            .cta-button { width: 100%; text-align: center; padding: 18px 0; }
        }
    </style>
</head>
<body>

    <section class="hero">
        <div class="preheader">FOR AMBITIOUS ENTREPRENEURS STUCK UNDER $10K/MONTH</div>
        <h1>The Exact 3-Phase System To Go From $0 to $1M/Month By Rebuilding Your Habits & Mastering The 4 C’s of Leverage</h1>
        <p class="subheader">Without wasting another year on broken business models from gurus who peaked in 2018.</p>
        
        <div class="vsl-container">
            <div class="vsl-play-button">
                <svg viewBox="0 0 448 512"><path d="M424.4 214.7L72.4 6.6C43.8-10.3 0 6.1 0 47.9V464c0 37.5 40.7 60.1 72.4 41.3l352-208c31.4-18.5 31.5-64.1 0-82.6z"/></svg>
            </div>
        </div>

        <a href="#cta" class="cta-button">BOOK YOUR STRATEGY CALL</a>
    </section>

    <div class="container">

        <section id="problem">
            <h2>Does Your Bank Account Even *Look* Like You're Ambitious?</h2>
            <p>Let's be honest.</p>
            <p>You're putting in the hours. 12, 14, maybe 16 hours a day staring at a screen.</p>
            <p>You tell your friends you're busy... "building an empire."</p>
            <p>But that Stripe notification sound is collecting dust. And your bank account is dangerously close to where it was six months ago.</p>
            <p>You've tried it all. The agency models, the e-com stores, the freelancing gigs. You buy the courses. You watch the YouTube videos until your eyes burn.</p>
            <p>You feel the burn of another Friday night spent "grinding" while your friends are out, living lives that look suspiciously like the ones you claim you're working toward.</p>
            <p>The worst part isn't the work.</p>
            <p>It's the gnawing fear in the back of your mind at 3 AM... the one that whispers...</p>
            <p><b>"What if this is it? What if I waste my 20s and end up a mediocre guy with big dreams and a small bank account?"</b></p>
            <p>That fear of falling behind, of becoming another cautionary tale... it's heavier than any workload.</p>
            <p>You see other guys—no smarter than you—suddenly hitting $10k, $20k, $50k a month. It feels like they got a secret memo you missed.</p>
            <p>There *is* a memo. But it's not what you think.</p>
        </section>

        <section id="story">
            <h2>I Hit My First $10k Month By Accident... And It Almost Broke Me.</h2>
            <p>A few years ago, I was you.</p>
            <p>My browser history was a graveyard of "get rich quick" ideas. SMMA. Dropshipping. Affiliate marketing. You name it, I tried it.</p>
            <p>I was obsessed with finding the *one perfect business model*. The one "hack" that would change everything.</p>
            <p>After burning through my savings, I finally pieced together enough clients to hit a $10,000 month. I thought I'd made it.</p>
            <p>I was wrong.</p>
            <p>That "success" was built on a foundation of sand. 16-hour days, endless client calls, zero systems, and a caffeine addiction that would kill a horse.</p>
            <p>The second I tried to scale, it all fell apart. I was trapped. Making more money just meant more work, more stress, and less life.</p>
            <p>The breakthrough didn't come from a new tactic.</p>
            <p>It came when I realized the "gurus" were all selling a lie. They sell you *what* to do (their model), but they never teach you *how to think* and *who to be* at each new level of income.</p>
            <p>The mindset and habits that get you to $10k/month will burn you out before you reach $50k.</p>
            <p>And the strategy that gets you to $100k will cap you long before $1M.</p>
            <p>I stopped looking for a better business model and started building a system for a better *operator*... me. I mapped out the exact shifts in habits, mindset, and leverage required for each stage of growth. I called it The 3 Phases of Scaling. It's the system that took me past $15M in revenue, and it has nothing to do with one specific business.</p>
        </section>

        <section id="solution">
            <h2>The Reason You're Stuck is You're Using a Level 1 Strategy to Fight a Level 3 Battle.</h2>
            <p>Success isn't one long road. It's a video game with different levels, and each level requires a new controller.</p>
            <p>Here’s the map nobody shows you:</p>
            
            <h3>Phase 1: The Grind ($0 → $10k/month)</h3>
            <p>This is about brute force and replacing your distractions with high-income habits. Forget scaling. Your only job is to master a valuable skill and sell it until your knuckles bleed. We surgically remove the "time-wasters"—the video games, the weed, the broke friends—and install the non-negotiable habits of a 6-figure earner.</p>
            
            <h3>Phase 2: The Leverage ($10k → $100k/month)</h3>
            <p>You can't work harder to get here. You have to work smarter. This is where you master <b>The Four C’s of Leverage:</b></p>
            <ul class="benefits-list">
                <li><b>Content:</b> Build an audience that knows, likes, and trusts you... so they buy without you having to hard-sell.</li>
                <li><b>Capital:</b> Use your money to make more money through ads, investments, and hiring. Your dollars become your employees.</li>
                <li><b>Collaboration:</b> Tap into other people's audiences and authority to grow 10x faster than you could alone.</li>
                <li><b>Code:</b> Systematize and automate everything that doesn't require your unique genius, buying back your time.</li>
            </ul>

            <h3>Phase 3: The Vision ($100k → $1M+/month)</h3>
            <p>You are no longer the doer. You are the architect. This level is about leadership, vision, and building a world-class team that can run and scale the machine without you. You work *on* the business, not *in* it. This is where true freedom is built.</p>
            <p>Trying to use "Grind" tactics in the "Leverage" phase is why you're burnt out and stuck.</p>
            <p>You're playing the wrong game.</p>
        </section>
        
        <section id="product">
            <h2>This Isn't Another Course. It's a Mentorship to Re-Code Your Brain for 7-Figures.</h2>
            <p>If you want another 80-hour video course full of rehashed tactics, this is NOT for you.</p>
            <p>Those things are designed to make you *feel* productive, not actually *get* results. They're a one-size-fits-all t-shirt for a custom-tailored problem.</p>
            <p>This is different.</p>
            <p>This is a direct mentorship where we first diagnose which *Phase* you're in. Then, we give you the exact, personalized playbook to master that Phase and graduate to the next.</p>
            <p>It's about installing the right mindset, habits, and leverage strategy for *your specific situation*.</p>
            <ul class="benefits-list">
                <li><b>Get a tailored roadmap</b> based on your income level, so you stop wasting time on advice that doesn't apply to you yet.</li>
                <li><b>Direct access via Instagram DM</b> for when you're stuck, need feedback, or have a question that can't wait for a weekly Q&A call.</li>
                <li><b>Master the systems for scaling</b> so you can finally make more money while working less, not more.</li>
                <li><b>Shortcut years of painful trial and error</b> by applying the exact frameworks I used to scale past $15M in personal revenue.</li>
            </ul>
            <p>We're not just giving you a fish. We're rebuilding you into a fisherman who can conquer any ocean.</p>
        </section>

        <section id="cta">
            <div class="offer-box">
                <h2>Ready To Install The Playbook For Your First $10k, $100k, or $1M Month?</h2>
                <p>My time is my most valuable asset. Because of that, I can't work with everyone.</p>
                <p>I only partner with ambitious entrepreneurs who are sick of being mediocre and are ready to do the actual work it takes to build an empire.</p>
                <p>This is for killers, not hobbyists.</p>
                <p>If that's you, click the button below to book a call. This isn't a high-pressure sales pitch. It's a strategy call where we'll diagnose your situation and see if you're a fit for the program. If you are, great. If not, you'll still walk away with more clarity than you've had all year.</p>
                <p><b>If you aren't prepared to invest in yourself to solve a problem that's costing you hundreds of thousands of dollars, do not book a call.</b></p>
                <a href="#cta-link" class="cta-button">APPLY FOR THE MENTORSHIP</a>
            </div>
        </section>
        
        <section id="faq">
            <h2>Your Questions, Answered.</h2>
            <div class="faq-item">
                <p class="faq-question">"This sounds expensive. What's the investment?"</p>
                <p class="faq-answer">Expensive compared to what? Wasting another 3-5 years of your life stuck at your current income? The cost of inaction—of staying broke and frustrated—is infinitely higher than any investment in the right guidance. We can discuss the numbers on our call if you're a good fit.</p>
            </div>
            <div class="faq-item">
                <p class="faq-question">"Is this just another guru scam?"</p>
                <p class="faq-answer">I've generated over $15M in revenue using these exact systems. My students' results speak for themselves. The only scam is the belief that you can get to 7-figures by watching free YouTube videos from guys who rent their Lamborghinis. This is real mentorship for real results.</p>
            </div>
            <div class="faq-item">
                <p class="faq-question">"I'm just starting out / I'm already at $20k/month. Will this work for me?"</p>
                <p class="faq-answer">Yes. The entire model is built on The 3 Phases of Scaling. We don't give a beginner the playbook for a veteran. We assess exactly where you are and give you the specific, step-by-step strategy to conquer your current level and advance to the next.</p>
            </div>
            <div class="faq-item">
                <p class="faq-question">"I don't have enough time for this."</p>
                <p class="faq-answer">This program isn't about giving you *more* work. It's about making the work you're already doing 100x more effective. The goal is to install systems and leverage that *buy back your time*. If you feel like you don't have time now, that's the clearest sign that your current approach is broken and you need this more than anyone.</p>
            </div>

            <div style="text-align: center; margin-top: 3rem;">
                <a href="#cta-link" class="cta-button">BOOK YOUR STRATEGY CALL NOW</a>
            </div>
        </section>

    </div>

</body>
</html>
