# User-Registration

<html>
<head>
   
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f2f2f2;
        }

        .container {
            width: 400px;
            margin: 40px auto;
            background-color: #ffffff;
            padding: 20px;
            border-radius: 8px;
        }

        h2 {
            text-align: center;
        }

        label {
            display: block;
            margin-top: 12px;
        }

        input[type="text"],
        input[type="email"],
        input[type="password"] {
            width: 100%;
            padding: 8px;
            margin-top: 5px;
        }

        .gender-group {
            margin-top: 5px;
        }

        .error {
            color: red;
            font-size: 14px;
        }

        button {
            width: 100%;
            margin-top: 20px;
            padding: 10px;
            background-color: #007bff;
            color: white;
            border: none;
            font-size: 16px;
            cursor: pointer;
        }

        button:hover {
            background-color: #0056b3;
        }
    </style>
</head>
<body>

<div class="container">
    <h2>Registration Form</h2>

    <form onsubmit="return validateForm()">

        <label>Name</label>
        <input type="text" id="name">
        <div class="error" id="nameError"></div>

        <label>Email</label>
        <input type="email" id="email">
        <div class="error" id="emailError"></div>

        <label>Password</label>
        <input type="password" id="password">
        <div class="error" id="passwordError"></div>

        <label>Confirm Password</label>
        <input type="password" id="confirmPassword">
        <div class="error" id="confirmPasswordError"></div>

        <label>Mobile Number</label>
        <input type="text" id="mobile">
        <div class="error" id="mobileError"></div>

        <label>Gender</label>
        <div class="gender-group">
            <input type="radio" name="gender" value="Male"> Male
            <input type="radio" name="gender" value="Female"> Female
        </div>
        <div class="error" id="genderError"></div>

        <label>
            <input type="checkbox" id="terms"> I agree to the Terms & Conditions
        </label>
        <div class="error" id="termsError"></div>

        <button type="submit">Register</button>
    </form>
</div>

<script>
    function validateForm() {
        let valid = true;

       
        document.querySelectorAll(".error").forEach(error => {
            error.innerText = "";
        });

        let name = document.getElementById("name").value.trim();
        let email = document.getElementById("email").value.trim();
        let password = document.getElementById("password").value;
        let confirmPassword = document.getElementById("confirmPassword").value;
        let mobile = document.getElementById("mobile").value.trim();
        let gender = document.querySelector('input[name="gender"]:checked');
        let termsAccepted = document.getElementById("terms").checked;

               if (name === "") {
            document.getElementById("nameError").innerText = "Please enter your name";
            valid = false;
        }

       
        let emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
        if (!emailRegex.test(email)) {
            document.getElementById("emailError").innerText = "Please enter a valid email";
            valid = false;
        }

                if (password.length < 8) {
            document.getElementById("passwordError").innerText =
                "Password must be at least 8 characters long";
            valid = false;
        }

       
        if (password !== confirmPassword) {
            document.getElementById("confirmPasswordError").innerText =
                "Passwords do not match";
            valid = false;
        }

                if (!/^[0-9]{10}$/.test(mobile)) {
            document.getElementById("mobileError").innerText =
                "Enter a valid 10-digit mobile number";
            valid = false;
        }

                if (!gender) {
            document.getElementById("genderError").innerText =
                "Please select your gender";
            valid = false;
        }

                if (!termsAccepted) {
            document.getElementById("termsError").innerText =
                "You must accept the terms and conditions";
            valid = false;
        }

        return valid;
    }
</script>

</body>
</html>
