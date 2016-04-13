These routes have been used for testing email-sending and user account-creation during development. 

### Creates a user account using the provided data. 
```python
@auth.route('/register', methods=['GET', 'POST'])
def register():
    user = User(email='', password='', first_name='', last_name='')
    db.session.add(user)
    db.session.commit()
    return 'User was added.'
```


### Sends an email to the user email-adress provided in the user-query. An account is required. 
```python
@auth.route('/email')
def email():
    user = User.query.filter_by(email='').first()

    if user is not None:
        token = user.generate_email_login_token()
        send_email(user.email, 'Login',
                   'auth/email/login_email', user=user, token=token)
        return 'Email sent'
    else:
        abort(404)
```