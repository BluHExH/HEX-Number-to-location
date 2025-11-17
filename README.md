# By For Inbox Me Telegram : @hackerhex9
# 📱 Advanced Real Number to Location & Information Tool

A comprehensive phone number lookup and information gathering tool designed specifically for Termux automation and command-line usage. This tool provides detailed information about phone numbers including location, carrier, timezone, spam detection, and more.

## 🌟 Features

### Core Functionality
- **Phone Number Validation**: Validate phone numbers from 232+ countries
- **Location Detection**: Get geographical location and country information
- **Carrier Information**: Identify the mobile carrier/network operator
- **Timezone Detection**: Find the timezone(s) associated with the number
- **Line Type Detection**: Identify mobile, landline, VoIP, toll-free numbers
- **Spam Detection**: Advanced spam/fraud detection with multiple sources
- **Number Formatting**: Support for international, national, and E164 formats

### 🗺️ Map Visualization & Geocoding
- **Interactive Maps**: Real-time interactive maps showing phone number locations
- **Precise Coordinates**: Get exact latitude/longitude coordinates
- **Batch Mapping**: Visualize multiple phone numbers on a single map
- **Heatmap Generation**: Density visualization of phone number locations
- **Color-coded Markers**: Visual spam detection with colored map markers
- **Multiple Map Providers**: Support for OpenStreetMap and other providers
- **Web-based Maps**: Full-featured web interface with interactive maps

### 📱 Termux Integration
- **Clipboard Support**: Read from and write to system clipboard
- **Contact Integration**: Extract numbers from contact lists
- **Tasker Automation**: Full integration with Termux:Tasker
- **Command Line Wrapper**: Easy command-line access
- **History Tracking**: Maintain lookup history with timestamps
- **Multiple Output Formats**: Table, JSON, and CSV output options

### 🌐 Web Interface Features
- **Professional Web UI**: Modern, responsive web interface
- **Real-time Lookup**: Instant phone number validation in browser
- **Interactive Dashboard**: Complete lookup management system
- **Batch Processing Web Tool**: Process multiple numbers via web interface
- **Live Map Visualization**: Interactive maps with real-time updates
- **Statistics Dashboard**: Visual analytics and usage statistics
- **Mobile-Friendly**: Works perfectly on mobile devices
- **Export Capabilities**: Download maps and results in various formats

### Advanced Features
- **Batch Processing**: Extract and process multiple numbers from text
- **API Integration**: Enhanced data via Numverify and IPQualityScore APIs
- **Configuration Management**: Customizable settings and preferences
- **Error Handling**: Robust error handling and logging
- **Cross-Platform**: Works on Termux, Linux, and other Unix systems

## 🚀 Quick Start

### Installation (Termux)

1. **Clone or download the tool:**
   ```bash
   git clone https://github.com/BluHExH/HEX-Number-to-location
   cd phonelookup-tool
   ```

2. **Run the automated setup script:**
   ```bash
   ./setup_termux.sh
   ```

3. **Start using the tool:**
   ```bash
   ./phonelookup.py +1234567890
   ```

### Manual Installation

1. **Install Python dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Make the script executable:**
   ```bash
   chmod +x phonelookup.py
   ```

3. **Run your first lookup:**
   ```bash
   python3 phonelookup_enhanced.py +1234567890
   ```

4. **Start the web interface:**
   ```bash
   ./start_web_interface.sh
   # Then open http://localhost:5000 in your browser
   ```

## 📋 Requirements

### Core Dependencies
- **Python 3.8+**: Main programming language
- **phonenumbers**: Phone number parsing and validation
- **requests**: HTTP requests for API integration

### Termux-Specific Dependencies
- **termux-api**: For Android device integration
- **Termux:API app**: Required for clipboard and device features

### Optional Dependencies
- **colorama**: Colored terminal output
- **tabulate**: Formatted table output
- **folium**: Interactive map generation
- **flask**: Web interface framework
- **geopy**: Geocoding and coordinate lookup
- **webbrowser**: Browser integration for map viewing

## ⚙️ Configuration

### Basic Configuration

The tool uses a `config.json` file for settings:

```json
{
  "numverify_api_key": "",
  "ipquality_api_key": "",
  "default_country": "US",
  "output_format": "table",
  "save_history": true,
  "history_file": "lookup_history.json",
  "spam_detection": true,
  "location_lookup": true
}
```

### API Key Setup

For enhanced features, obtain free API keys:

#### Numverify API
1. Visit [https://numverify.com/](https://numverify.com/)
2. Sign up for a free account (100 requests/month free)
3. Copy your API key to `config.json`

#### IPQualityScore API
1. Visit [https://www.ipqualityscore.com/](https://www.ipqualityscore.com/)
2. Sign up for a free account (5,000 requests/month free)
3. Copy your API key to `config.json`

## 📖 Usage Examples

### Basic Phone Number Lookup

```bash
# International format with map
./phonelookup_enhanced.py +14155552671

# National format with country code
./phonelookup_enhanced.py "415-555-2671" --country US

# Extract from text with batch map
./phonelookup_enhanced.py --extract "Call me at 415-555-2671 or 212-555-1234"

# Start web interface
./start_web_interface.sh
```

### Enhanced Map Integration

```bash
# Lookup with interactive map
./phonelookup_enhanced.py +14155552671

# Batch processing with maps
./batch_lookup_enhanced.py sample_numbers.txt

# Generate heatmap only
./batch_lookup_enhanced.py numbers.txt --heatmap-only

# Web interface with live maps
./start_web_interface.sh
```

### Termux Integration

```bash
# Lookup from clipboard with map
./phonelookup_enhanced.py --clipboard

# Copy results to clipboard
./phonelookup_enhanced.py +14155552671 --copy

# JSON output with coordinates
./phonelookup_enhanced.py +14155552671 --format json
```

### Advanced Usage

```bash
# Disable spam detection
./phonelookup.py +14155552671 --no-spam

# View lookup history
./phonelookup.py --history

# Custom configuration file
./phonelookup.py +14155552671 --config my_config.json

# CSV output for spreadsheet import
./phonelookup.py +14155552671 --format csv
```

## 📊 Output Formats

### Table Format (Default)
```
============================================================
📱 PHONE NUMBER LOOKUP RESULTS
============================================================

📋 Basic Information:
  • International: +1 415-555-2671
  • National:      (415) 555-2671
  • E164:          +14155552671

🌍 Location Information:
  • Country:       US (+1)
  • Location:      Novato, CA
  • Timezones:     America/Los_Angeles

📶 Network Information:
  • Carrier:       AT&T Mobility LLC
  • Line Type:     MOBILE
  • Valid:         ✓ Yes
  • Possible:      ✓ Yes

✅ Spam Detection:
  • Is Spam:       No
  • Spam Score:   5/100
  • Sources:       Numverify line type
```

### JSON Format
```json
{
  "international_format": "+1 415-555-2671",
  "national_format": "(415) 555-2671",
  "country_name": "US",
  "location": "Novato, CA",
  "carrier": "AT&T Mobility LLC",
  "number_type": "MOBILE",
  "is_valid": true,
  "spam_info": {
    "is_spam": false,
    "spam_score": 5
  }
}
```

### CSV Format
```csv
international_format,national_format,country_name,location,carrier,number_type,is_valid
+1 415-555-2671,(415) 555-2671,US,Novato, CA,AT&T Mobility LLC,MOBILE,True
```

## 🤖 Termux:Tasker Integration

### Setup

1. **Install Termux:Tasker** from F-Droid
2. **Create a Tasker task** to run the lookup tool
3. **Use the provided integration script** at `~/.termux/tasker/phonelookup.sh`

### Example Tasker Task

```
Action: Code → Run Script
File: ~/.termux/tasker/phonelookup.sh
Parameter: %CUTTER1 (from clipboard or input)
```

### Automation Examples

- **Auto-lookup unknown numbers**: Monitor call logs and auto-lookup
- **SMS spam detection**: Check incoming messages against spam databases
- **Contact enrichment**: Add location info to new contacts
- **Business intelligence**: Analyze phone number patterns

## 🔧 Command Line Options

```
usage: phonelookup.py [-h] [--country COUNTRY] [--format {table,json,csv}]
                      [--clipboard] [--extract EXTRACT] [--config CONFIG]
                      [--copy] [--no-spam] [--no-location] [--history]
                      [number]

Advanced Real Number to Location & Information Tool

positional arguments:
  number                Phone number to lookup

optional arguments:
  -h, --help            show this help message and exit
  --country COUNTRY, -c COUNTRY
                        Default country code (e.g., US, UK, IN)
  --format {table,json,csv}, -f {table,json,csv}
                        Output format (default: table)
  --clipboard           Lookup phone number from clipboard
  --extract EXTRACT, -e EXTRACT
                        Extract phone numbers from text
  --config CONFIG       Configuration file path
  --copy                Copy results to clipboard (Termux only)
  --no-spam             Disable spam detection
  --no-location         Disable detailed location lookup
  --history             Show lookup history
```

## 🌍 Supported Countries

The tool supports phone numbers from 232+ countries and territories including:

- **North America**: US, Canada, Mexico
- **Europe**: UK, Germany, France, Spain, Italy, Russia
- **Asia**: India, China, Japan, South Korea, Singapore
- **Middle East**: UAE, Saudi Arabia, Israel
- **Africa**: South Africa, Egypt, Nigeria
- **Oceania**: Australia, New Zealand
- **South America**: Brazil, Argentina, Chile

## 🛠️ Troubleshooting

### Common Issues

#### "Invalid phone number format"
- Ensure the number includes country code (+1, +44, etc.)
- Try specifying the country with `--country` parameter
- Check for extra spaces, dashes, or parentheses

#### "API request failed"
- Verify your internet connection
- Check API keys in `config.json`
- Monitor API usage limits

#### "Termux:API not available"
- Install Termux:API app from F-Droid
- Grant necessary permissions in Android settings
- Restart Termux after installing the app

#### "Clipboard access denied"
- Grant storage permission to Termux
- Install Termux:API app
- Use `termux-setup-storage` command

### Debug Mode

Enable verbose logging by setting environment variable:

```bash
export PHONELOOKUP_DEBUG=1
./phonelookup.py +1234567890
```

## 📝 Changelog

### Version 1.0.0 (2024-01-01)
- ✨ Initial release
- 🌍 Support for 232+ countries
- 📱 Termux integration with clipboard support
- 🛡️ Advanced spam detection
- 📊 Multiple output formats
- 🤖 Tasker automation support
- 📚 Comprehensive documentation

## 🤝 Contributing

Contributions are welcome! Please feel free to submit issues and enhancement requests.

### Development Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com/BluHExH/HEX-Number-to-location
   cd phonelookup-tool
   ```

2. **Install development dependencies:**
   ```bash
   pip install -r requirements.txt
   pip install pytest black flake8
   ```

3. **Run tests:**
   ```bash
   pytest tests/
   ```

4. **Format code:**
   ```bash
   black phonelookup.py
   ```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Google's libphonenumber**: For the amazing phone number parsing library
- **Numverify**: For providing phone validation API
- **IPQualityScore**: For spam detection services
- **Termux Team**: For creating this amazing Android terminal environment
- **Open Source Community**: For all the amazing tools and libraries



---

**Made with ❤️ BluHExH**

⭐ If you find this tool useful, please consider giving it a star on GitHub!
