Let's say you have simple HTML form, which submits request to backend, performs validation and enters a record in database and send response back to different page or reload same page with success/error message. 

This is sample user.dtl file:

```html
<form action="/user/create" method="POST">
    <input class="input" name="username" type="email" placeholder="Username" />
    <input class="button is-link" type="submit" value="Submit" />
</form>
```
You can return a map with success message or validation error.

```erlang
{ok, Result} =  user_template:render([
                                     {form_data, maps:from_list(Data)},                
                                     {email_invalid, true},
                                     {email_invalid_msg, <<"Not a valid email format.">>}
                                    ]),
``` 

To show the validation error, you can do something like this:

```html
{% if email_invalid %}
    <p class="help is-danger">  {{ email_invalid_msg }} </p>
{% endif %}
```

If you also want to display values entered by user, you can add value attribute in <input> element like below.

```html
<form action="/user/create" method="POST">
    <input class="input" name="username" type="email" placeholder="Email" value="{{ form_data.username }}" />
    <input class="button is-link" type="submit" value="Submit" />
</form>
```