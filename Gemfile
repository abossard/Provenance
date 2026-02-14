source "https://rubygems.org"

#gem 'multipart-post'
gem "fastlane", ">= 2.183.0"
gem 'travis', '>= 1.12.0'
gem 'net-ssh'
gem "net-scp"
#gem "fastlane-plugin-badge"

plugins_path = File.join(File.dirname(__FILE__), 'fastlane', 'Pluginfile')
eval_gemfile(plugins_path) if File.exist?(plugins_path)

gem "danger-xcodebuild", "~> 0.0.6"
