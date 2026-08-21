

# Teachable Scraper Script
Ruby script using [mechanize](https://github.com/sparklemotion/mechanize) to scrape and create backups of course and lecture text content from [teachable.com](https://teachable.com)

# Usage

Copy <code>secrets_example.rb</code> to <code>secrets.rb</code>, then add <code>USER</code>, <code>PASS</code>, and <code>LOGIN_URL</code> string constants in same directory as <code>scrape.rb</code>.

Note: <code>LOGIN_URL</code> must be the login page of the course <b>NOT</b> http://teachable.com/login

<code>$ gem install mechanize</code>

<code>$ ruby scrape.rb</code>

View results in <code>results.txt</code>
