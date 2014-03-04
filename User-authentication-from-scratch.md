First we prepare our spec. We start with a User model.

```ruby
require 'spec_helper'

describe User do
end
```
Our spec fails as intended.

...

So we implement a simple solution.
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