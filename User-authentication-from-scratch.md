First, as a User I want to be able to sign up. Usually I am on the home page and click on a link to visit the sign-up-page.

```ruby
feature 'Signup' do

  background do
    visit root_path
  end

  scenario 'Creating a new User account' do
    click_on 'Sign up'
    page.must_have_content 'Sign up'
  end
end
```

-

####Step 1 - How to begin
First we prepare our spec in `path_to_your_app/spec/models/user_spec.rb`. We start with a User model.
```ruby
require 'spec_helper'

describe User do
end
```
We run our spec.
```
bundle exec rspec spec/models/user_spec.rb
```
Our spec fails as intended.
```
path_to_your_app/spec/models/user_spec.rb:3:in `<top (required)>': uninitialized constant User (NameError)
```
So we implement a simple solution. We add the User class either in the spec or in its appropriate place, i.e. `path_to_your_app/app/models/user.rb` .
```ruby
class User < ActiveRecord::Base
end
```
We run our spec. And our spec is green again.
####Step 2 - Testing for a valid User
At first we add an example for a valid User object which we incrementally adjust to our needs. Our only requirement for now is that a fresh User object must be valid.
```ruby
describe 'valid attributes' do
  it 'is valid with all necessary attributes set to valid values' do
    user = User.new
    expect(user).to be_valid
  end
end
```
Of course our spec runs green as any ActiveRecord object without validations is supposed to be valid.
####Step 3 - Adding a password attribute
Next we want our User to have a password attribute. We can put it into its own context but this is only a matter of taste or best practice.
```ruby
context 'attributes' do
  describe 'password' do
    it 'returns a password' do
      user = User.new
      expect(user).to respond_to :password
    end

    it 'sets a password' do
      user = User.new
      expect(user).to respond_to :password=
    end
  end
end
```
We implement a simple solution in the User class. As we want to get and set passwords we use Ruby attr_accessor for getter and setter methods.
```ruby
class User < ActiveRecord::Base
  attr_accessor :password
end
```
We run the spec. And we're back to green.
####Step 4 - Adding validation on password
Next we want our User to be invalid if it has a blank password, that means if it is nil or an empty String.
We are going to request the creation of a User so our validation has to trigger after User is instantiated in the controller action and before it is saved to the database.

Because the creation is requested via a form submission we get an empty String as a password if we enter none.

We write the spec.
```ruby
context 'on create' do
  context 'is invalid if' do
    it 'has no password' do
      user = User.new(password: '')
      expect(user).to be_invalid
    end
  end
end
```
Our spec fails as intended.
```
1) User on create is invalid if has no password
   Failure/Error: expect(user).to be_invalid
     expected invalid? to return true, got false
```
We implement our first validation.
```ruby
class User < ActiveRecord::Base
  attr_accessor :password

  validates :password, presence: true
end
```
And we're back to...red?! D'oh!
Of course this is our valid User spec because a User with a blank password is no longer valid.
So we update this example.
```ruby
describe 'is valid if' do
  it 'has all necessary attributes set to valid values' do
    user = User.new(password: 'secret')
    expect(user).to be_valid
  end
end
```
And we should be back on green.
####Step 5 - Validating password while updating a User
Next we want any User to be able to update her password. Of course it has to be validated as well. We already have that behaviour implemented. But we want it to behave different.

Because we are in a Model spec we have to find a way to distinguish between creating and updating a User.

There may be unexplored and better ways. Let's start to assume a user being updated by creating one and setting its password right after it has been saved successfully.

```ruby
context 'on update' do
  context 'is valid if' do
    it 'has no password' do
      user = User.create(password: 'secret')
      user.password = ''
      expect(user).to be_valid
    end
  end
end
```
Of course, our spec fails because we already implemented validation on a blank password. So how do we keep validation on create and reenable a blank password on update? We use the :on option of ActiveRecord::Validations.

```ruby
class User < ActiveRecord::Base
  attr_accessor :password

  validates :password, presence: true, on: :create
end
```
Our spec is green. But now we have a problem. On each update submitting no password results in an empty new password because there is no validation. Hm, let's try something else.

We use the validation as we don't need it right now. But we make sure that an empty password doesn't overwrite the recent password by accident. So we overwrite the password setter to keep the password in case of a blank password and set it else.
```ruby
class User < ActiveRecord::Base
  attr_accessor :password

  validates :password, presence: true, on: :create

  def password=(unencrypted_password)
    unless unencrypted_password.blank?
      @password = unencrypted_password
    end
  end
end
```

####Step 6 - Add a password confirmation
But it would be nice that any further attributes, i.e. an email should be updateable without entering a password everytime. So we have two concurring requirements. Furthermore it is best practice to confirm a password to avoid any typos.

We start with an additional password_confirmation attribute on creation.
```ruby
describe 'attributes' do
  it 'has a password' do
    user = User.new
    expect(user).to respond_to :password
  end

  it 'has a password confirmation' do
    user = User.new
    expect(user).to respond_to :password_confirmation
  end
end
```
Run. Fail. Yay. Implement. Run. Yay.
```ruby
class User < ActiveRecord::Base
  attr_accessor :password, :password_confirmation

  validates :password, presence: true
end
```
Next like for password, we want password_confirmation to be present on creation.
```ruby
context 'on create' do
  context 'is invalid if' do
    it 'has no password confirmation' do
      user = User.new(password_confirmation: '')
      expect(user).to be_invalid
    end
  end
end
```
We implement the validation. We run the spec. We are back to green.
```ruby
class User < ActiveRecord::Base
  attr_accessor :password, :password_confirmation

  validates :password, presence: true
  validates :password_confirmation, presence: true
end
```
```ruby
```