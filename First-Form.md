<!DOCTYPE HTML>
<html>
    <head></head>
    <body>
        <h1>Regisration Form</h1>
        <p>Now that we've learned about all of the different types of form tags, let's create a registration form using only HTML. When registering for any website, whether it's for an email account, a social media platform, or even this bootcamp, you are submitting a form! You will be using lots and lots of forms over the next few months to send data to your backend so let's get comfortable creating some forms.</p>
        <p>
            <label for="first_name">First Name:</label>
            <input type="text" id="first_name" name="first_name">
        </p>
        <p>
            <label for="last_name">Last Name:</label>
            <input type="text" id="last_name" name="last_name">
        </p>
        <p>
            <label for="email">Email:</label>
            <input type="text" id="email" name="email"></p>
        <p>
            <label for="password">Password:</label>
            <input type="password" id="password" name="password">
        </p>
        <p>
            <label for="password_confirm">PW Confirm:</label>
            <input type="password" id="password" name="password">
        </p>
        <p>
            <label for="birthday">Birthday:</label>
            <input type="date" id="date" name="birthday">
        </p>
        <p>
            <input type="radio" id="male" name="gender" value="male">
            <label for="male">Male</label>
            <input type="radio" id="male" name="gender" value="female">
            <label for="female">Female</label>
            <input type="radio" id="other" name="other" value="other">
            <label for="other">Other</label>
        </p>
        <p>
            <label for="short_description">A short description of yourself:</label>
            <p></p>
            <textarea name="description"></textarea>
        </p>
        <p>
            <label for="favorite_language">Favorite Language</label>
            <select name="favorite_language">
            <option value="HTML">HTML</option>    <option value="JavaScript">JavaScript</option>
            <option value="CSS">CSS</option>
        </select>
        </p>
        <p>
            <input type="hidden" name="id" value="7">
            <input type="submit" value="Submit">
        </p>
    </body>

</html>