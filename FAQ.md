## FAQ

Here we'll find a list of frequently asked questions. Please [reach out](https://www.webdevpath.co/contact) in case you don't find the answer you are looking for here or on the other documentation pages. Feedback and new questions are welcome and appreciated!

<br />

### The Project

<details>
  <summary><em>Why this project was created?</em></summary>
  <br/>
<p>The <a href='https://github.com/Web-Dev-Path' target='_blank'>Web Dev Path</a> is an open-source initiative created in 2020 to provide a comprehensive path for tech professionals to work in a team environment.</p>
 <p>We help UI/UX designers, web developers, and project managers starting their careers in tech understand the dynamic of working remotely and communicating through <a href='https://slack.com/' target='_blank'>Slack</a> to manage, design, and develop web products. To do so, we are coding a <a href='https://www.webdevpath.co/' target='_blank'>platform</a> in <a href='https://nextjs.org/' target='_blank'>Next.js</a>. The platform was designed by our UI/UX team by using <a href='https://www.figma.com/' target='blank'>Figma</a> while following our design guidelines created by the team. The development team codes the features by following <a href='https://github.com/Web-Dev-Path/web-dev-path/wiki' target='_blank'>our development guidelines</a> based on the best practices while learning version control.</p>
 <p>To learn more about the project, please visit <a href='https://www.webdevpath.co/' target='_blank'>our website</a> and <a href='https://github.com/Web-Dev-Path/web-dev-path' target='blank'>GitHub repository</a>. Feel free to <a href='https://www.webdevpath.co/contact' target='_blank'>reach out</a> if you have questions!</p>
</details>

<br/>

<details>
  <summary><em>Why does the project purpose to offer guidance on using version control in a team environment instead of just 1:1 mentorship?</em></summary>
 <br/>
 <p>Using GitHub by yourself is different than using that in a team environment.</p> 
 <p>When working in a team, it's expected you know how to clone a project repository, do your own local setup, and know the processes to submit your solution in a way that communicates your ideas clearly to the other members who will review your work. It's also expected you know how to review your colleague's work.</p>
 <p>That expected skill is usually not covered in courses and, when the junior developer gets the chance to be part of a professional team, it is not uncommon for no one is available to teach that from scratch since seniors are busy folks. You can definitely learn how to code by yourself with focus and discipline, but you can only learn how to do it in a team if you are a team member, right?</p>
 <p>Finally, when you learn how to use version control in a team professionally, you speed up your learning process since you then know how to communicate your struggles and solutions through a document your colleagues can understand. That document will live in the repository and it is searchable, which means that people will be able to research and pick your brain if necessary in the future.</p>
</details>

<br/>

<details>
  <summary><em>What are we doing now and what are the project goals?</em></summary>
 <br/>
 <p>In 2022, we're finishing building <a href='https://www.webdevpath.co/' target='_blank'> our platform</a> in <a href='https://nextjs.org/' target='_blank'>Next.js</a> by adding a blog so the Web Dev Path community can share their learning journey.</p> 
 <p>Next year, besides refactoring our codebase by implementing <a href='https://www.typescriptlang.org/' target='_blank'>TypeScript</a> and probably <a href='https://styled-components.com/' target='_blank'>styled-components</a>, we will design and code the portal where Nonprofit organizations are sharing the web projects they need help with. Our job will be to promote those projects while helping to match available tech professionals to those organizations' needs.</p>
</details>

<br/>

### Technical details (the cool stuff 🥷 😎 )

<details>
  <summary><em>How to get started with the codebase and/or the project in general? </em></summary>
  <br/>
<p>The first step is to read every single page of this wiki to understand if this experience is what you're looking for. Then, just reach out to our <a href="mailto:hello@webdevpath.co">email</a> telling us about your journey in the industry so far and how you think the project can help you. After that, you will be added to our Slack platform, where all the conversations happen on specific channels simulating a real company experience!</p>
 <p>If you're a developer or a developer <em>wannabe</em>, you can also clone our repository locally to start familiarizing yourself with the codebase. Once on Slack, you'll be also added as a team member to our repository. </p>
 <p>Don't worry if you don't understand everything at first. The plan is to make you comfortable with reading documentation, reviewing pull requests, and communicating with your team. Eventually, you will be confident enough to submit your solutions.</p>
</details>

<br/>

<details>
  <summary><em>Why do I see a reCaptcha and a MailChimp error after cloning the repository locally? </em></summary>
  <br/>
<p>The <code>.env</code> file means "environment" and it is a file where to add the secret variables that need to live on the server. Because they're very sensitive data, we have the MailChimp and reCaptcha credentials there, they're never committed to the repository. You will see that is being "ignored" on the <code>.gitignore</code> file.</p>
 <p>Without adding those credentials, when running the project locally, you notice some MailChimp console errors and both MailChimp and reCaptcha don't work.</p>
 <p>Once you're a project team member, please reach out to the project team lead on Slack to get those credentials.</p>
</details>
