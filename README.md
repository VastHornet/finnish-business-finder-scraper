[Finnish Business Finder Scraper](https://apify.com/agenscrape/finnish-business-finder-scraper?fpr=data)

# Finder.fi Business Scraper - Finnish Companies Data Extractor

Extract comprehensive business data from Finder.fi, Finland's premier business directory with over 400,000 companies. Get complete contact information, location data, social media profiles, and business intelligence for any Finnish company or industry.

## 🎯 Why Use This Scraper?

- **Comprehensive Data**: 20+ fields per company including contact details, location, social media, and business metrics
- **Fast & Reliable**: Extract hundreds of companies in seconds with built-in retry logic
- **Easy to Use**: Simply enter keywords and get structured data ready for use
- **No Coding Required**: User-friendly interface with example data
- **Multiple Export Formats**: Download as JSON, CSV, Excel, XML, or RSS

## 📊 Data You'll Extract

### Company Information

- Official company name and trading name
- Business ID (Y-tunnus)
- Company form (Oy, Oyj, Tmi, etc.)
- Business status and category
- Main line of business

### Contact Details

- **Phone numbers** (primary and mobile)
- **Email addresses**
- **Website URL**
- Social media profiles (Facebook, Instagram, LinkedIn)

### Location & Address

- Street address
- Postal code and post office
- City and province
- **GPS coordinates** (latitude/longitude) for mapping
- Map links

### Business Intelligence

- Opening hours and current status (open/closed)
- Logo and images
- Business description
- Premium listing status
- Relevance score

## 💼 Perfect For

### Lead Generation

Build targeted B2B contact lists for sales and marketing campaigns in the Finnish market.

### Market Research

Analyze competitors, industry landscapes, and market opportunities across Finland.

### Sales Prospecting

Find and connect with potential clients in specific industries or locations.

### Business Intelligence

Gather comprehensive company data for due diligence, partnerships, or investment research.

### Data Enrichment

Enhance your existing databases with detailed Finnish business information and GPS coordinates.

### Local Marketing

Target businesses in specific cities or regions for localized marketing campaigns.

## 🚀 How to Use

### 1. Enter Search Keywords

Add one or more search terms in Finnish or English:

- **By Industry**: `ravintola` (restaurant), `kahvila` (cafe), `kampaamo` (hairdresser)
- **By Service**: `taksi` (taxi), `hotelli` (hotel), `rakennusliike` (construction)
- **By Category**: `autokorjaamo` (car repair), `konsultointi` (consulting)

### 2. Set Extraction Limits (Optional)

- **Unlimited**: Set to `0` to extract all available results
- **Limited**: Specify maximum results per keyword (e.g., 100, 500)

### 3. Run & Download

Click run and download your data in your preferred format within minutes.

## 📋 Input Parameters

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| **Keywords** | Array | Yes | Search terms to find businesses (e.g., "ravintola", "hotelli") |
| **Max Results Per Keyword** | Number | No | Limit results per keyword (0 = unlimited, default: 0) |

## 📦 Output Format

Data is returned as structured JSON, easily convertible to CSV, Excel, or other formats:

```
{
  "id": "863560",
  "companyOfficialName": "Example Company Oy",
  "name": "Business Name",
  "businessId": "1234567-8",
  "primaryPhone": "+358 40 123 4567",
  "email": "info@example.fi",
  "streetAddress": "Kauppakatu 1",
  "cityName": "Helsinki",
  "postalCode": "00100",
  "postOffice": "HELSINKI",
  "latitude": "60.1699",
  "longitude": "24.9384",
  "provinceName": "Uusimaa",
  "mainLineOfBusinessName": "Restaurant",
  "mainSuperCategoryName": "Food Services",
  "companyUrl": "https://www.example.fi",
  "facebookUrl": "https://facebook.com/example",
  "instagramUrl": "https://instagram.com/example",
  "companyForm": "Osakeyhtiö",
  "openingHours": "ma-pe 10-18, la 10-15",
  "openNow": true,
  "businessDescription": "Quality Finnish cuisine",
  "keyword": "ravintola"
}
```

## 🎯 Use Case Examples

### Example 1: Restaurant Lead Generation

**Input**: `["ravintola", "kahvila"]` with max 200 per keyword
**Output**: 400 restaurants and cafes with phone numbers, emails, and locations
**Use**: Build a targeted list for food delivery service partnerships

### Example 2: Regional Business Analysis

**Input**: `["rakennusliike", "remonttiyritys"]` unlimited
**Output**: Complete list of construction companies across Finland
**Use**: Market analysis for building materials supplier

### Example 3: Local Service Mapping

**Input**: `["kampaamo", "parturi"]` with max 500
**Output**: 500 hair salons with GPS coordinates and opening hours
**Use**: Create an interactive map of beauty services

### Example 4: B2B Contact Database

**Input**: `["IT-konsultointi", "ohjelmistoyritys", "tietoturva"]`
**Output**: Tech companies with full contact details and social media
**Use**: Build contact list for software sales team

## ✨ Key Features

- ✅ **No Browser Automation**: Fast API-based extraction
- ✅ **Built-in Retry Logic**: Automatic error handling
- ✅ **Proxy Rotation**: Ensures reliable data collection
- ✅ **Pagination Handling**: Automatically extracts all pages
- ✅ **Clean Structured Data**: Ready to import into CRM or database
- ✅ **Social Media Included**: Facebook, Instagram, LinkedIn profiles
- ✅ **GPS Coordinates**: Perfect for mapping applications
- ✅ **Opening Hours**: Current business hours and status

## 🔧 Integration Ready

Export data directly to:

- **Google Sheets**: For easy sharing and collaboration
- **Excel/CSV**: For data analysis and reporting
- **CRM Systems**: Salesforce, HubSpot, Pipedrive
- **Databases**: MySQL, PostgreSQL, MongoDB
- **APIs**: Via Apify's REST API or webhooks

## 📈 Pricing & Performance

- **Pay per run**: Only pay for what you use
- **Fast execution**: Extract 100s of companies in under a minute
- **Scalable**: From small lists to comprehensive databases
- **Cost-effective**: More affordable than manual research or expensive databases

## 🇫🇮 Finnish Market Coverage

Access data from Finland's most comprehensive business directory covering:

- All major cities: Helsinki, Espoo, Tampere, Turku, Oulu
- All regions: Uusimaa, Pirkanmaa, Varsinais-Suomi, and more
- All industries: Services, retail, manufacturing, IT, construction
- All business types: Corporations, partnerships, sole traders

## 🚀 Get Started Now

1. Click "Try for Free"
2. Enter your search keywords
3. Configure extraction limits
4. Run the scraper
5. Download your data

Start extracting valuable Finnish business data in minutes!

---

*Need help or have questions? Check the Apify documentation or contact support.*