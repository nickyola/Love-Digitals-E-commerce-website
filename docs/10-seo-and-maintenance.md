
# Chapter 10: SEO, Search Engine Visibility and Ongoing Maintenance

← Back to Main README

## 10.1 Introduction

After deploying LoveDigitals Importation Hub, I worked on improving the website's search engine visibility and establishing operational practices for maintaining the production application.

Having a live website is important, but search engines must also be able to discover, crawl and understand its public pages.

This chapter documents the technical SEO improvements, metadata configuration, sitemap, robots.txt, Google Search Console integration, search visibility monitoring and ongoing application maintenance.

It also covers backup and recovery arrangements and the continuous improvement of the production environment.

## 10.2 Search Engine Optimisation

Search Engine Optimisation (SEO) involves improving a website's structure, content and technical configuration so search engines can understand its pages and potentially display them in relevant search results.

For LoveDigitals Importation Hub, I focused on the technical SEO configuration of the production website.

The improvements included:

- Branded page titles.
- Meta descriptions.
- Robots directives.
- Googlebot directives.
- Canonical URL configuration.
- Open Graph metadata.
- XML sitemap.
- robots.txt configuration.
- Google Search Console verification.
- Search indexing inspection and monitoring.

These improvements established an initial technical SEO foundation for the production application.

## 10.3 Website Metadata Configuration

I updated the website's HTML metadata to provide search engines and social platforms with meaningful information about the application.

### Page Title

The configured website title is:

```html
<title>LoveDigitals Importation Hub | Quality Products Online</title>
```

This provides a branded title instead of the default development title.

### Meta Description

I added a meta description to communicate the purpose of the website to search engines.

A meaningful description helps search engines understand the page and may be used when generating search result snippets.

### Robots Metadata

Robots directives were configured to guide search engine crawlers on how public pages should be handled.

### Googlebot Metadata

Googlebot-specific metadata was also included as part of the SEO configuration.

### Canonical URL

Canonical metadata was added to identify the preferred URL for the homepage.

This helps communicate the primary version of the page to search engines.

### Open Graph Metadata

Open Graph metadata was included to improve how website information is presented when shared on supported social platforms.

![LoveDigitals SEO Metadata Configuration](SEOMetadata.jpg)

*Figure 10.1: Production HTML metadata configuration showing the website title, meta description, crawler directives, canonical URL and Open Graph metadata.*

## 10.4 robots.txt Configuration

I created a robots.txt file to provide crawler instructions and identify the website sitemap.

The configured content is:

```text
User-agent: *
Allow: /
Sitemap: https://lovedigitals.online/sitemap.xml
```

The file is available at:

https://lovedigitals.online/robots.txt

This configuration allows crawlers to access the website's public pages and provides the sitemap location.

The robots.txt file communicates crawling instructions. It does not guarantee that a page will be indexed.

![LoveDigitals Robots.txt Configuration](Robots.jpg)

*Figure 10.2: Production robots.txt file containing crawler directives and the sitemap URL.*

## 10.5 XML Sitemap Configuration

I created an XML sitemap to identify important public pages on the website.

The sitemap is available at:

https://lovedigitals.online/sitemap.xml

The submitted sitemap includes these six public URLs:

1. Homepage.
2. Product listing page.
3. LoveDigitals information page.
4. Contact page.
5. Privacy policy.
6. Copyright policy.

The sitemap provides search engines with a structured list of public URLs that should be considered for discovery and crawling.

Submitting a sitemap does not guarantee that every URL will be indexed. Search engines independently determine whether and when individual pages are indexed.

![LoveDigitals XML Sitemap](Sitemap.jpg)

*Figure 10.3: Production XML sitemap containing the public URLs submitted for search engine discovery.*

## 10.6 Google Search Console Integration

I configured Google Search Console to monitor the website's search visibility and indexing status.

### Domain Verification

The website was verified as a domain property using a DNS TXT record configured through Namecheap.

This established ownership of the domain within Google Search Console.

![Google Search Console Domain Verification](GoogleVerification.jpg)

*Figure 10.4: Google Search Console domain ownership verification.*

### Sitemap Submission

After verification, I submitted the sitemap:

https://lovedigitals.online/sitemap.xml

Google Search Console confirmed that the sitemap was processed successfully and reported six discovered pages.

Discovered pages represent URLs identified through the sitemap and do not necessarily mean that all six pages have been indexed.

![Google Search Console Sitemap Submission](GoogleSitemap.jpg)

*Figure 10.5: Google Search Console confirming successful sitemap processing and six discovered pages.*

### URL Inspection

I used the URL Inspection tool to inspect the production homepage:

https://lovedigitals.online/

Google Search Console confirmed that the URL was on Google and that the page was indexed at the time of inspection.

The inspection also showed that the page was served over HTTPS.

![Google Search Console URL Inspection](URLInspection.jpg)

*Figure 10.6: Google Search Console confirming that the LoveDigitals Importation Hub homepage was indexed and eligible to appear in Google Search results at the time of inspection.*

Indexing confirms that Google has included the inspected page in its index. It does not guarantee a particular search ranking, search position or continuous visibility.

## 10.7 React and SEO Considerations

Because the frontend is built with React and Vite, I also considered how the application's client-side rendering approach affects search engine discovery.

Technical SEO is particularly important for applications where page content and navigation are rendered through JavaScript.

The current configuration provides important metadata and crawler guidance for the production website.

Further SEO improvements may include:

- More descriptive metadata for individual product pages.
- Unique page titles for important routes.
- Product-specific descriptions.
- Improved category page metadata.
- Structured data where appropriate.
- Crawlable internal navigation links.
- Continued review of search engine crawling and indexing.
- Evaluation of rendering improvements as the application grows.

These improvements can help search engines better understand individual pages rather than relying only on general homepage metadata.

## 10.8 Search Visibility Monitoring

Google Search Console provides information that helps monitor how the website performs in Google Search.

Areas to review include:

- Indexed pages.
- Pages excluded from indexing.
- Sitemap processing.
- Search queries.
- Impressions.
- Clicks.
- Search performance.
- Crawling and indexing issues.

Regular monitoring helps identify technical issues and opportunities for further SEO improvements.

![Google Search Performance Report](SearchPerformance.jpg)

*Figure 10.7: Google Search Console performance report showing the initial search visibility metrics for LoveDigitals Importation Hub.*

The captured three-month report showed zero clicks and zero impressions at the time of documentation.

This represents the historical performance baseline from that report, not a statement about the website's current search performance.

Continued monitoring will help evaluate changes in search visibility over time.

## 10.9 Application Maintenance

Deploying a website is not the end of development.

LoveDigitals Importation Hub requires ongoing maintenance to keep the application reliable, secure and functional.

Important maintenance areas include:

### 10.9.1 Frontend Maintenance

- Reviewing frontend errors.
- Updating dependencies carefully.
- Testing responsive layouts.
- Reviewing navigation and user experience.
- Building and deploying frontend updates.
- Verifying production API connectivity.

### 10.9.2 Backend Maintenance

- Monitoring backend processes.
- Reviewing application logs.
- Fixing API errors.
- Updating dependencies.
- Reviewing authentication and security.
- Testing important application workflows.
- Verifying backend service availability.

### 10.9.3 Database Maintenance

- Monitoring database connectivity.
- Reviewing database performance.
- Maintaining data integrity.
- Reviewing database access permissions.
- Monitoring database resource utilisation.
- Maintaining backup and recovery procedures.

### 10.9.4 Payment and Wallet Maintenance

Financial functionality requires particular attention.

Maintenance activities include:

- Reviewing payment verification behaviour.
- Monitoring Paystack webhook processing.
- Reviewing wallet transactions.
- Checking refund records.
- Maintaining transaction safeguards.
- Investigating failed or unexpected payment operations.
- Verifying the consistency of payment and order records.

### 10.9.5 Cloud Infrastructure Maintenance

The AWS environment also requires ongoing attention.

Important areas include:

- EC2 instance health.
- Server resource utilisation.
- Security Group configuration.
- Nginx configuration.
- SSL certificate renewal.
- PM2 process status.
- Application logs.
- Infrastructure monitoring.
- Deployment workflow execution.

### 10.9.6 SEO Maintenance

SEO maintenance includes:

- Reviewing sitemap availability.
- Checking robots.txt.
- Monitoring Google Search Console.
- Reviewing indexing reports.
- Improving page metadata.
- Updating public website content.
- Checking for broken public URLs.

## 10.10 Database Backup and Recovery

Protecting production data is an important part of maintaining a reliable application.

LoveDigitals Importation Hub uses MongoDB Atlas as its managed database platform.

Database backup and recovery arrangements have been configured to help protect application data against unexpected failures, accidental data loss and other operational incidents.

The backup and recovery strategy forms part of the application's ongoing database maintenance responsibilities.

Important considerations include:

- Maintaining the configured database backup arrangements.
- Monitoring backup availability and status.
- Understanding the available recovery options.
- Protecting database credentials and access permissions.
- Maintaining data integrity during recovery operations.
- Reviewing recovery procedures when infrastructure or database configurations change.

The database contains important application information, including customer accounts, products, categories, carts, orders, wallet records, transactions, refunds and administrative data.

Appropriate backup and recovery practices help protect this information and support service continuity.

## 10.11 CI/CD and Deployment Improvements

LoveDigitals Importation Hub uses GitHub Actions to automate important frontend and backend deployment operations.

The project has two separate deployment workflows:

| Workflow | Responsibility |
|---|---|
| Deploy LoveDigitals Frontend | Builds and deploys the production frontend |
| Deploy LoveDigitals Backend | Updates the production backend and restarts its PM2 process |

The frontend workflow automates dependency installation, production builds and deployment of generated frontend files to the frontend EC2 instance.

The backend workflow connects to the backend EC2 instance, retrieves committed application updates and restarts the backend process using PM2.

These workflows reduce dependence on repetitive manual deployment operations and provide execution logs and deployment status information.

Further improvements may include:

- Automated unit and integration testing.
- More comprehensive deployment validation.
- Automated rollback procedures.
- Improved deployment health checks.
- More detailed monitoring and alerting.
- Expanded backup automation.
- Additional infrastructure security reviews.

These represent opportunities to strengthen the existing deployment automation rather than a claim that the current workflows already perform every listed operation.

For the infrastructure configuration and deployment workflow details, see Chapter 9: Deployment, AWS Infrastructure and CI/CD.

## 10.12 Documentation and Source Version Considerations

Some of the SEO improvements documented in this chapter were introduced during later production deployment work.

The original uploaded source-code ZIP represented an earlier version of the project. Its frontend/index.html still contained the default title:

```html
<title>frontend</title>
```

The later production improvements included:

- Branded website metadata.
- robots.txt.
- sitemap.xml.
- Google Search Console domain verification.
- Sitemap submission.
- Homepage URL inspection and indexing confirmation.

This distinction is important when comparing the original source snapshot with the later production website.

The production configuration and the original source archive should therefore be understood as representing different stages of the project's development.

## 10.13 Conclusion

Improving search engine visibility and maintaining a production application are ongoing engineering responsibilities.

By configuring website metadata, robots.txt, an XML sitemap and Google Search Console, I established an initial technical SEO foundation for LoveDigitals Importation Hub.

The application also incorporates ongoing maintenance practices across frontend development, backend services, database management, payment operations and cloud infrastructure.

Database backup and recovery arrangements contribute to protecting production data, while GitHub Actions provides automated deployment workflows for the frontend and backend.

The project will continue to evolve through application maintenance, infrastructure improvements, security reviews, deployment enhancements and further search optimisation.

---

← Previous: Deployment and AWS Infrastructure | [Back to Main README](../README.md) | [Back to Table of Contents](../README.md#documentation)
