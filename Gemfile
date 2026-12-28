source 'https://rubygems.org'

gemspec

group :development, :test do
  gem 'byebug'
end

if (version = ENV['ACTIVESUPPORT'])
  gem 'activesupport', "~> #{version}.0"
  # Older ActiveSupport encoders pass quirks_mode, which JSON 3 removed.
  gem 'json', '< 3' if Gem::Version.new(version) < Gem::Version.new('8.1')
end
if (version = ENV['JSON_SCHEMER'])
  gem 'json_schemer', "~> #{version}.0"
end
