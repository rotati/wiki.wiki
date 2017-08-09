## I. Installation
 1. Add PaperTrail to your Gemfile.
   `gem 'paper_trail'`
 2. Add a versions table to your database and an initializer file for configuration:
   * a) generate with `PaperTrail.config.track_associations = false`
   ```
   bundle exec rails generate paper_trail:install
   bundle exec rake db:migrate
   ```
   * b) generate with `PaperTrail.config.track_associations = true`

    ```
    bundle exec rails generate paper_trail:install --with_associations
    bundle exec rake db:migrate
    ```
 3. Add has_paper_trail to the models you want to track.
   ```
   class Application < ActiveRecord::Base
     has_paper_trail
   end
   ```
 4. If your controllers have a current_user method, you can easily track who is responsible for changes by adding a controller callback.
  ```
  class ApplicationController
    before_action :set_paper_trail_whodunnit
  end
  ```
## II. Configuration
  A common place to put these settings is in a Rails initializer file such as `config/initializers/paper_trail.rb` or in an environment-specific configuration file such as `config/environments/test.rb`.

  a). Add these lines to the `config/initializers/paper_trail.rb`



    ```
    // PaperTrail stores your changes as a JSON dump.
    PaperTrail.serializer = PaperTrail::Serializers::JSON
    // track association
    PaperTrail.config.track_associations = true
    // limit version fo tracking
    PaperTrail.config.version_limit = 5
    ```
