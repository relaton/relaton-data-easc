# frozen_string_literal: true

source "https://rubygems.org"

gem "psych", "~> 5.2.6"

gem "relaton",
    git: "https://github.com/relaton/relaton.git",
    branch: "main"

gem "pubid",
    git: "https://github.com/metanorma/pubid.git",
    branch: "main"

# relaton-fetch is the producer side: the shared crawler.yml (relaton/support)
# runs `bundle exec relaton-fetch <dataset>` while this Gemfile names the gem,
# instead of `bundle exec ruby crawler.rb`. Index-only: the adapter rebuilds the
# indexes and the record crawl (`exe/easc-fetch`) is unchanged. Revert to roll back.
gem "relaton-fetch", git: "https://github.com/relaton/relaton-fetch.git", branch: "main"

gem "thor",              "~> 1.3"
gem "nokogiri"
gem "net-http-persistent"
gem "activesupport", require: false

group :development, :test do
  gem "rspec", "~> 3.13"
  gem "webmock"
end
