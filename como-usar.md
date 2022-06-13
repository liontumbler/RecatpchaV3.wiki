ejemplo en html de como usar recaptcha

<pre>
    <script src="../recapchaV3/recaptchaV3.js"></script>
</pre>

<pre>
    <div id="recaptcha"></div>
</pre>

<pre>
<script type="text/javascript">
    let div = document.getElementById('recaptcha');
    let recapchav3 = new RecaptchaV3(div, 'keyPublic');

    //evento
    window.onload = function (e) {
        console.log('cargo');

        recapchav3.validarRV3S(function (valid) {
            console.log('valid :)', valid);
        })
    };
</script>
</pre>
