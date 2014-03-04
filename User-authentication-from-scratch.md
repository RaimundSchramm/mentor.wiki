First we prepare our spec. We start with a User model.

```ruby
require 'spec_helper'

describe User do
end
```
Our spec fails as intended.
```
bundle exec rspec spec/models/user_spec.rb
path_to_your_app/spec/models/user_spec.rb:3:in `<top (required)>': uninitialized constant User (NameError)
```
So we implement a simple solution. We add the User class either in the spec or in its appropriate place, i.e. app/models/user.rb .
```ruby
class User < ActiveRecord::Base
end
```
And our spec is green again.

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
We implement our first validation.

```ruby
class User < ActiveRecord::Base
  attr_accessor :password

  validates :password, presence: true
end
```

```ruby
```