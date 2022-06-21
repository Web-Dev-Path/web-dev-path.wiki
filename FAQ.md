## FAQ

Here we'll find a list with frequently asked questions. Please reach out to th eproject team lead on Slack in case you don't find the answer you are looking for here neither on the other documentation pages. Feedback and new questions are welcome and appreciated!

<details>
  <summary><em>Why do I see a reCaptcha and a MailChimp error after cloning the repository locally? </em></summary>
  <br/>
<p>The <code>.env</code> file means "environment" and it is a file where to add the secret variables that need to live on the server. Because they're very sensitive data, we have the MailChimp and reCaptcha credentials there, they're never committed to the repository. You will see that is being "ignored" on the <code>.gitignore</code> file.</p>
 <p>Without adding those credentials, when running the project locally, you notice some MailChimp console errors and both MailChimp and reCaptcha don't work.</p>
 <p>Once you're a project team member, please reach out to the project team lead on Slack to get those credentials.</p>
</details>

<br/>

<details>
  <summary><em>Why does the project purpose to offer guidance on using version control in a team environment instead of just 1:1 mentorship?</em></summary>
 <br/>
 <p>Using GitHub by yourself is way different from using that in a team environment.</p> 
 <p>When working in a team it is expected you know how to clone a project repository, do your local setup and know all the process to submit your solution in a way that communicates your ideas clearly to the other team members who will review your work. It is also expected you know how to review your colleagues work.</p>
 <p>That expected skill is usually not covered in courses and, when the junior developer gets the change to be part of a professional team, it is not uncommon there is no one available to teach that from scratch since seniors are busy folks.</p>
 <p>Finally, when you learn how to do use version control in a team professioanlly, you speed up your learning process since your then learn how to communicate your struggles and solutions through a document your colleagues can understand. That document will live in the repository and it is searcheable, which means that people will be able to research and pick your brain if necessary.</p>

</details>
