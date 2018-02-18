# Forms and Views

Always place your form on the main view!

This has to do with control flow in case of server side validation. We had this problem on the page event/show.html.twig, which rendered a partial view on EventCommitmentController, which created the enroll form.

After the submit button was hit, the partial action was directly called for form handling. **There was no possibility to re-render the event/show to visually show that the form was invalid!**

![Bild](../wiki/img/enrollFormValidationProblem.png)
