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
class User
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
class User
  attr_accessor :password
end
```