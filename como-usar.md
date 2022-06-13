ejemplo en html de como usar recaptcha

<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="utf-8" />
    <meta http-equiv="X-UA-Compatible" content="IE=edge" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
</head>

<body>
    <script src="../recapchaV3/recaptchaV3.js"></script>
    <div id="recaptcha"></div>
</body>

</html>
<script type="text/javascript">
    let div = document.getElementById('recaptcha');
    let recapchav3 = new RecaptchaV3(div, '6Le05FUgAAAAAAYnugySrTIwBuG7ZZ6bw_hesJ7c');

    //evento
    window.onload = function (e) {
        console.log('cargo');

        recapchav3.validarRV3S(function (valid) {
            console.log('valid :)', valid);
        })
    };
</script>
