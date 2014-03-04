First we prepare our spec `path_to_your_app/spec/models/user.rb`. We start with a User model.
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
So we implement a simple solution. We add the User class either in the spec or in its appropriate place, i.e. app/models/user.rb .
```ruby
class User < ActiveRecord::Base
end
```
We run our spec. And our spec is green again.

Next we want our User to have a password attribute.
```ruby
describe 'attributes' do
  it 'has a password' do
    user = User.new
    expect(user).to respond_to :password
  end
end
```
We implement a simple solution in the User class.
```ruby
class User < ActiveRecord::Base
  attr_accessor :password
end
```
And we're back to green.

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
We implement our first validation. And we're back to green.
```ruby
class User < ActiveRecord::Base
  attr_accessor :password

  validates :password, presence: true
end
```
Next we want any User to be able to update her password. Of course it has to be validated as well. We already have that behaviour implemented. But it would be nice that any further attributes, i.e. an email should be updateable without entering a password everytime. So we have two concurring requirements. Furthermore it is best practice to confirm a password to avoid any typos.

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