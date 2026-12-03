source "https://rubygems.org"

ruby file: ".ruby-version"

# The site is built by GitHub Actions (.github/workflows/pages.yml), not by the
# legacy github-pages gem, so any Jekyll version and plugin can be used.
# Run it locally with:
#
#     bundle exec jekyll serve
#
gem "jekyll", "~> 4.4"

# Theme: the site provides its own layouts but uses some of minima's includes
# (disqus_comments.html, google-analytics.html).
gem "minima", "~> 2.5"

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.17"
  gem "jekyll-seo-tag", "~> 2.8"
  gem "jekyll-paginate", "~> 1.1"
end

# Windows and JRuby do not include zoneinfo files, so bundle the tzinfo-data gem
gem "tzinfo-data", platforms: [:windows, :jruby]

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.2", platforms: [:windows]
