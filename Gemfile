source "https://rubygems.org"
git_source(:github) { |repo| "https://github.com/#{repo}.git" }

ruby "4.0.10"

gem "activestorage-scaleway-service", "~> 1.1"
gem "bootsnap", require: false
gem "breadcrumbs_on_rails", "~> 4.1"
gem "bugsnag", "~> 6.30"
gem "cssbundling-rails"
gem "devise", "~> 5.0"
gem "devise-i18n", "~> 1.16"
gem "dotenv-rails", "~> 3.2"
gem "image_processing", "~> 2.3"
gem "jsbundling-rails"
gem "pg", "~> 1.7"
gem "puma", "~> 8.2"
gem "rails", "~> 8.1"
gem "rails-i18n", "~> 8.1"
gem "simple_form", "~> 5.4"
gem "sprockets-rails"
gem "stimulus-rails"
gem "themoviedb", "~> 1.0"
gem "tzinfo-data", platforms: %i[ windows jruby ]

group :development, :test do
  gem "debug", platforms: %i[ mri windows ]
  gem "vcr", "~> 6.4"
  gem "webmock", "~> 5.1"
end

group :development do
  gem "annotaterb", "~> 4.26"
  gem "web-console"
end

group :test do
  gem "capybara"
  gem "selenium-webdriver"
  gem "simplecov", "~> 1.3"
  gem "webdrivers"
end
