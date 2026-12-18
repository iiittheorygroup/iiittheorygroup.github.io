# Ruby packages ("gems") needed to build the Jekyll part of the site.
# `bundle install` reads this file and records exact versions in Gemfile.lock.
# Commit both files so CI installs exactly what was tested locally.
source "https://rubygems.org"

# Gems in this group are loaded by Jekyll as plugins automatically.
group :jekyll_plugins do
  # The same bundle GitHub Pages used to build this site before we moved to
  # GitHub Actions: Jekyll itself, jekyll-remote-theme (for just-the-docs) and
  # jekyll-commonmark-ghpages (for `markdown: CommonMarkGhPages`).
  # See https://pages.github.com/versions/ for what it contains.
  gem "github-pages"
end

# Ruby 3+ no longer ships a web server; `jekyll serve` needs this one.
gem "webrick"
