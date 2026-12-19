<div align="center">

# ogg-ruby

<p align="center">
  <a href="https://rubygems.org/gems/ogg-ruby"><img src="https://img.shields.io/gem/v/ogg-ruby?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="https://rubygems.org/gems/ogg-ruby"><img src="https://img.shields.io/gem/dt/ogg-ruby?style=flat-square&amp;label=downloads&amp;color=4d69af" alt="Total RubyGems downloads"></a>
  <a href="ogg-ruby.gemspec"><img src="https://img.shields.io/badge/Ruby-3.1%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 3.1.0"></a>
  <a href="https://github.com/ydah/ogg-ruby/actions/workflows/main.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/ogg-ruby/main.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/license-MIT-356aa0?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/ydah/ogg-ruby/actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/ogg-ruby/codeql.yml?style=flat-square&amp;branch=main&amp;label=CodeQL" alt="CodeQL status"></a>
  <a href="https://github.com/ydah/ogg-ruby/actions/workflows/zizmor.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/ogg-ruby/zizmor.yml?style=flat-square&amp;branch=main&amp;label=zizmor" alt="zizmor status"></a>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/changelog-history-626b80?style=flat-square" alt="Changelog"></a>
  <a href="https://github.com/ydah/ogg-ruby/issues"><img src="https://img.shields.io/github/issues/ydah/ogg-ruby?style=flat-square&amp;label=issues" alt="Open issues"></a>
</p>

<p align="center">
  <a href="#requirements">Requirements</a> · <a href="#installation">Installation</a> · <a href="#usage">Usage</a> · <a href="#license">License</a>
</p>

</div>

Ruby FFI bindings for [libogg](https://xiph.org/ogg/), the OGG container format library.

## Requirements

- Ruby 3.1+
- libogg installed on your system

### Installing libogg

**macOS:**

```bash
brew install libogg
```

**Debian/Ubuntu:**

```bash
sudo apt-get install libogg-dev
```

**Fedora/RHEL:**

```bash
sudo dnf install libogg-devel
```

## Installation

Add this line to your application's Gemfile:

```ruby
gem "ogg-ruby"
```

And then execute:

```bash
bundle install
```

Or install it yourself as:

```bash
gem install ogg-ruby
```

## Usage

### Encoding (Packet → StreamState → Page)

```ruby
require "ogg"

stream = Ogg::StreamState.new(1) # serial number

# Add packets to the stream
packet = Ogg::Packet.new(data: "Hello, OGG!", bos: true, granulepos: 0, packetno: 0)
stream.packetin(packet)

packet2 = Ogg::Packet.new(data: "More data", eos: true, granulepos: 1, packetno: 1)
stream.packetin(packet2)

# Extract pages
pages = []
while (page = stream.flush)
  pages << page.to_s
end

stream.clear
```

### Decoding (SyncState → Page → StreamState → Packet)

```ruby
require "ogg"

sync = Ogg::SyncState.new

# Write encoded data into sync
sync.write(encoded_page_data)

# Extract pages
while (page = sync.pageout)
  # Create a stream decoder with the same serial number
  stream = Ogg::StreamState.new(page.serialno)
  stream.pagein(page)

  # Extract packets
  while (packet = stream.packetout)
    puts packet.data
  end

  stream.clear
end

sync.clear
```

## Thread Safety

libogg functions are not thread-safe. Do not share `SyncState` or `StreamState` objects across threads without external synchronization.

## License

The gem is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).
