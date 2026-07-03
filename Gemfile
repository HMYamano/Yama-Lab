source "https://rubygems.org"

# GitHub Pages 本番環境と同じバージョンでローカルプレビューするための gem。
# `bundle install` → `bundle exec jekyll serve` でプレビューできます。
gem "github-pages", group: :jekyll_plugins

# Ruby 3.0 以降で標準 gem から外れたものを補完
gem "webrick", "~> 1.8"

# Windows / JRuby 向けのタイムゾーンデータ（他OSでは無害）
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end
