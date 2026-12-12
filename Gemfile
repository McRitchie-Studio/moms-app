source "https://rubygems.org"

ruby "3.3.11"

# Bundle edge Rails instead: gem "rails", github: "rails/rails", branch: "main"
gem "rails", "~> 8.1.3", ">= 8.1.3.1"
# The modern asset pipeline for Rails [https://github.com/rails/propshaft]
gem "propshaft"
# Use postgresql as the database for Active Record
gem "pg", "~> 1.1"
# Use the Puma web server [https://github.com/puma/puma]
gem "puma", ">= 5.0"
# Use JavaScript with ESM import maps [https://github.com/rails/importmap-rails]
gem "importmap-rails"
# Hotwire's SPA-like page accelerator [https://turbo.hotwired.dev]
gem "turbo-rails"
# Hotwire's modest JavaScript framework [https://stimulus.hotwired.dev]
gem "stimulus-rails"
# Build JSON APIs with ease [https://github.com/rails/jbuilder]
gem "jbuilder"

# Studio engine — shared passwordless auth, theme, error logging, UI components
gem "studio-engine", "~> 0.115", ">= 0.133.0" # 0.133.0 is the floor. It ships studio/_page_header with its action slot and Studio.crumbs (from 0.131), which the library, digest, book and slideshow headers render (config/initializers/studio_crumbs.rb, task moms-app-standard-page-headers); below 0.131 boot raises on Studio.crumbs. 0.115.1 ships the Node tooling package (Studio::NodeTooling and the studio:node:link/check tasks): test/lib/javascript_unit_test.rb links its node:test importmap hook, and test/lib/node_tooling_test.rb holds the app to its pins (task satellites-adopt-node-tooling). 0.114.2 makes Tailwind CSS-first: app/assets/tailwind/application.css carries no @config, and the engine entry it imports (host.css) brings the theme tokens, the dark: variant, the scan of the engine views and the motion layer; below 0.114.2 that entry is engine.css alone and the build loses every engine class (task satellites-adopt-css-first-tailwind). From 0.93.0 Sluggable settles a nameless member's user-<id> slug inside the create, and app/models/user.rb has no hook of its own: below it such a row commits with the bare "user-" slug and the unique slug index refuses the next one. The app also needs what earlier releases brought. 0.91.1 draws POST /login only for an app with :password in auth_methods; this app is passwordless and has no controller of its own answering that route, so an older engine would tell a member from a stranger in one request. 0.84 has studio_site_footer, which the layout calls. 0.77 has Studio::S3 on an S3-compatible endpoint, which storage on R2 uses. 0.31 serves magic links as Studio::Link rows at the short /l/<token>, so the studio_links table is required (installed by `bin/rails studio_engine:install:migrations`); without it the first sign-in raises Studio::Link::MissingTable. 0.30 has the shared environment banner: the layout renders studio/banners/environment and nothing else, and the partial gates itself (hidden in production, shown on QA via QA_ENV), owns the label, and links the Local Inbox only where /_studio/local_emails resolves.

# Tailwind CSS (the engine ships its component classes as v4 utilities)
gem "tailwindcss-rails", "~> 4.5"

# Environment variables in development/test
gem "dotenv-rails", groups: [ :development, :test ]

# Google OAuth sign-in
gem "omniauth"
gem "omniauth-google-oauth2"
gem "omniauth-rails_csrf_protection", "~> 1.0"

# Use Active Model has_secure_password [https://guides.rubyonrails.org/active_model_basics.html#securepassword]
# gem "bcrypt", "~> 3.1.7"

# Windows does not include zoneinfo files, so bundle the tzinfo-data gem
gem "tzinfo-data", platforms: %i[ windows jruby ]

# Use the database-backed adapters for Rails.cache, Active Job, and Action Cable
gem "solid_cache"
gem "solid_queue"
gem "solid_cable"

# Reduces boot times through caching; required in config/boot.rb
gem "bootsnap", require: false

# Deploy this application anywhere as a Docker container [https://kamal-deploy.org]
gem "kamal", require: false

# Add HTTP asset caching/compression and X-Sendfile acceleration to Puma [https://github.com/basecamp/thruster/]
gem "thruster", require: false

# Use Active Storage variants [https://guides.rubyonrails.org/active_storage_overview.html#transforming-images]
gem "image_processing", "~> 2.0", ">= 2.0.3"
# Declared directly: image_processing 2 no longer brings ruby-vips. Without the gem,
# Active Storage silently skips Vips.block_untrusted, its guard against hostile image
# files. 2.2.1 is the first version that has it. `require: false` stays: ruby-vips
# binds libvips at require time, so boot would die on a machine without the library.
# Guarded by test/lib/vips_dependency_test.rb.
gem "ruby-vips", ">= 2.2.1", "< 3", require: false

group :development, :test do
  # See https://guides.rubyonrails.org/debugging_rails_applications.html#debugging-with-the-debug-gem
  gem "debug", platforms: %i[ mri windows ], require: "debug/prelude"

  # Audits gems for known security defects (use config/bundler-audit.yml to ignore issues)
  gem "bundler-audit", require: false

  # Static analysis for security vulnerabilities [https://brakemanscanner.org/]
  gem "brakeman", require: false

  # Omakase Ruby styling [https://github.com/rails/rubocop-rails-omakase/]
  gem "rubocop-rails-omakase", require: false
end

group :development do
  # Use console on exceptions pages [https://github.com/rails/web-console]
  gem "web-console"
end

group :test do
  # Use system testing [https://guides.rubyonrails.org/testing.html#system-testing]
  gem "capybara"
  gem "selenium-webdriver"
end
