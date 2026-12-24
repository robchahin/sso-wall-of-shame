# frozen_string_literal: true

source "https://rubygems.org"

ruby file: ".ruby-version"

gem "jekyll", "~> 4.4"
# Liquid uses BigDecimal, which is no longer a default gem in Ruby 3.4.
gem "bigdecimal", "~> 4.0"
# Octokit uses Faraday's retry middleware when it is available.
gem "faraday-retry", "~> 2.0"

# GitHub Pages deploys the artifact built by our workflow. Keep the plugins
# used by the site and its Markdown pages directly in the bundle.
group :jekyll_plugins do
  gem "jekyll-default-layout", "~> 0.1"
  gem "jekyll-github-metadata", "~> 2.16"
  gem "jekyll-optional-front-matter", "~> 0.3"
  gem "jekyll-readme-index", "~> 0.3"
  gem "jekyll-relative-links", "~> 0.6"
  gem "jekyll-seo-tag", "~> 2.9"
  gem "jekyll-titles-from-headings", "~> 0.5"
end
