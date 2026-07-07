[Aurelinne Details Spider](https://apify.com/getdataforme/aurelinne-details-spider?fpr=data)

## Description

This Apify Actor efficiently scrapes comprehensive lab-grown diamond product data from Aurelinne, including names, descriptions, variants, prices, images, and availability....

---

# Aurelinne Details Spider

## Introduction

The Aurelinne Details Spider is a powerful Apify Actor designed to extract detailed product information from Aurelinne's website, focusing on lab-grown diamonds. It efficiently scrapes comprehensive data including product names, descriptions, variants, pricing, and availability, enabling users to gather high-quality insights for various business and research purposes. This Actor ensures reliable data extraction with built-in error handling and rate limiting to respect website policies.

## Features

- **Comprehensive Data Extraction**: Scrapes detailed product information, including descriptions, variants, prices, and images from Aurelinne's diamond listings.
- **High Reliability**: Handles dynamic web content and provides structured JSON output for easy integration.
- **Performance Optimized**: Processes multiple URLs concurrently with efficient scraping techniques to minimize runtime.
- **Error Resilience**: Includes robust error handling to manage network issues, timeouts, and unexpected page structures.
- **Flexible Input**: Accepts a list of URLs for targeted scraping, allowing customization for specific products or categories.
- **Data Quality Assurance**: Extracts data in a clean, normalized format, ensuring consistency across outputs.
- **Apify Integration**: Seamlessly runs on the Apify platform with support for scheduling, monitoring, and exporting results.

## Input Parameters

| Parameter | Type | Required | Description | Example |
| --- | --- | --- | --- | --- |
| Urls | array | Yes | A list of URLs pointing to Aurelinne product pages to scrape. Must be valid HTTP/HTTPS URLs. Minimum 1 URL required. | ["[https://aurelinne.com/products/2-59ct-pear-lab-grown-diamond-colour-fancy-vivid-blue-clarity-vs1-igi-certified](https://aurelinne.com/products/2-59ct-pear-lab-grown-diamond-colour-fancy-vivid-blue-clarity-vs1-igi-certified)"] |

## Example Usage

### Input JSON

```
{
  "Urls": [
    "https://aurelinne.com/products/2-59ct-pear-lab-grown-diamond-colour-fancy-vivid-blue-clarity-vs1-igi-certified"
  ]
}
```

### Output JSON

```
[
  {
    "ProductGroupID": "10718467981615",
    "Name": "2.59ct Pear Lab Grown Diamond (Colour Fancy Vivid Blue, Clarity VS1, IGI Certified)",
    "Category": "diamond",
    "Description": {
      "Type": "Lab",
      "Lab Grown Diamond Shape": "Pear",
      "Pear Carat": "2.59",
      "Blue Intensity": "Fancy",
      "Fancy Vivid Overtone": "N/A",
      "N/A Clarity": "VS1",
      "VS1 Cut": "N/A",
      "N/A Polish": "Excellent",
      "Excellent Symmetry": "Excellent",
      "Excellent Fluorescence": "None",
      "None Measurements": "11.69x7.35x4.32mm",
      "60% Depth": "58.8%",
      "IGI Certificate Number": "LG691540082",
      "LG691540082 Certificate PDF": "View",
      "2.59 Colour": "Blue",
      "11.69x7.35x4.32mm L/W Ratio": "1.59",
      "1.59 Table": "60%",
      "58.8% Certificate": "IGI"
    },
    "Brand": "Aur\u00e9linne",
    "Variants": [
      {
        "VariantID": "51749647515951",
        "SKU": "2311189798885829",
        "VariantName": "2.59ct Pear Lab Grown Diamond (Colour Fancy Vivid Blue, Clarity VS1, IGI Certified) - 2.59ct Pear Lab Grown Diamond (Colour Fancy Vivid Blue, Clarity VS1, IGI Certified)",
        "ImageURL": "https://aurelinne.com/cdn/shop/files/1_fd76f159-d5d6-457e-9db4-9f5e24c53a92.webp?v=1754695843&width=1920",
        "Price": "671.00",
        "Currency": "USD",
        "Availability": "http://schema.org/OutOfStock",
        "ProductURL": "https://aurelinne.com/products/2-59ct-pear-lab-grown-diamond-colour-fancy-vivid-blue-clarity-vs1-igi-certified?variant=51749647515951"
      }
    ],
    "actor_id": "Sq471avY1DN970euy",
    "run_id": "ZW4VuhzqZPcloJC7V"
  }
]
```

## Use Cases

- **Market Research and Analysis**: Gather detailed diamond specifications for trend analysis and pricing comparisons in the jewelry market.
- **Competitive Intelligence**: Monitor competitors' product offerings, prices, and availability on Aurelinne to inform business strategies.
- **Price Monitoring**: Track price fluctuations for specific lab-grown diamonds to optimize purchasing or selling decisions.
- **Content Aggregation**: Collect product data for creating catalogs, databases, or e-commerce integrations.
- **Academic Research**: Extract data on diamond characteristics for studies in gemology, materials science, or consumer behavior.
- **Business Automation**: Automate data collection for inventory management, reporting, or automated alerts on product updates.

## Installation and Usage

1. Search for "Aurelinne Details Spider" in the Apify Store
2. Click "Try for free" or "Run"
3. Configure input parameters
4. Click "Start" to begin extraction
5. Monitor progress in the log
6. Export results in your preferred format (JSON, CSV, Excel)

## Output Format

The Actor outputs data in JSON format as an array of objects, each representing a scraped product. Key fields include:

- **ProductGroupID**: Unique identifier for the product group.
- **Name**: Full product name.
- **Category**: Product category (e.g., "diamond").
- **Description**: Detailed object with attributes like shape, carat, color, clarity, etc.
- **Brand**: Manufacturer or brand name.
- **Variants**: Array of variant objects, each with ID, SKU, name, image URL, price, currency, availability, and product URL.
- **actor_id** and **run_id**: Metadata for the Apify run.

Data is normalized for consistency, with prices in USD and availability indicated via schema.org standards.

## Support

For custom/simplified outputs or bug reports, please contact:

- Email: [support@getdataforme.com](mailto:support@getdataforme.com)
- Subject line: "custom support"
- Contact form: [https://getdataforme.com/contact/](https://getdataforme.com/contact/)

We're here to help you get the most out of this Actor!