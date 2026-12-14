# Meeting 2 minutes

Group 6 · 2026-11-03

Public extract from [Issue #2](https://github.com/532362009/group6_Cybersecurity_Project/issues/2). Personal details and blank fields are omitted.

## 1. Identification of Phishing Website Characteristics

**Item 1.1**

- URL Length: Phishing URLs are often intentionally long to facilitate deception.
- Presence of the '@' Symbol: Including an '@' symbol in a URL causes the browser to ignore the preceding content and proceed directly to the actual (malicious) destination address.
- Use of IP Addresses Instead of Domain Names: URLs that use raw IP addresses (e.g., 192.168.1) are frequently associated with malicious sites.
- Number of Subdomains: An excessive number of dots (e.g., in a structure like `sub.sub.sub.domain.com`) is a common red flag.
- Inclusion of Sensitive Keywords: The presence of terms such as "login," "verify," or "bank."
- Form Submission Destination (Form Action): The domain to which a form submits data differs from the current site's domain, or the destination is empty or set to "about:blank."
- Web Redirects: The use of numerous hidden redirects.
- Disabled Right-Click or Hidden Status Bar: The use of JavaScript to prevent users from inspecting the actual destination links.
- Domain Age: Phishing sites typically have a very short lifespan; their domains are often registered only recently.
- DNS Records: The absence of valid DNS resolution records.
- SSL/TLS Certificates: The use of free, easily obtained certificates, or certificates issued by untrusted authorities.

URL Anomalies

- Misspellings or Variations: Phishing URLs often feature subtle alterations to legitimate addresses—such as adding or omitting a letter, or substituting characters (e.g., using the digit '0' for the letter 'o', or '1' for 'l').
- Non-standard Top-Level Domains (TLDs): While major, legitimate organizations typically use standard TLDs (e.g., .com, .gov.cn), phishing sites often employ free or obscure TLDs (such as .xyz, .top, .club, or various international domains that do not require official registration/filing).
- Lack of a Security Certificate (HTTPS): Many phishing sites fail to implement encrypted connections (using `http://` instead of `https://`), or the browser’s security indicator may display an "insecure" warning or point to an untrusted certificate authority. 2. Flaws in Page Appearance and Design

- Crude Imitation: While these sites may copy the logos, color schemes, and layouts of legitimate websites, the execution is often poor—images may be blurry, and the page elements may be misaligned.
- Limited Functionality: Legitimate websites typically feature a wide range of sub-sections, customer service centers, and help documentation. In contrast, phishing sites are often "straight to the point," consisting of only one or a few pages designed solely to trick you into filling out a form.
- Requests for Sensitive Information: Immediately upon opening the page—or after a simple interaction—a pop-up may appear, demanding that you enter credentials such as usernames and passwords, national ID numbers, bank card details, CVV codes, payment PINs, or SMS verification codes.

3. Methods of Distribution and Enticement

- Access via Phishing Links or Messages: These sites rarely appear in the top results of search engines. Instead, users are typically directed to them through unsolicited emails, links shared in social media groups, SMS messages ("smishing"), or fraudulent QR codes.
- Creating a Sense of Urgency or Temptation: The content is often designed to provoke fear or appeal to greed—for example, claiming "Your account has been frozen due to a policy violation; please verify immediately," "Your reward points are about to expire; log in to redeem them," or "You’ve won a prize; please provide your details to claim it." These tactics exploit feelings of anxiety or greed to pressure users into acting impulsively.

Let’s go into more detail.

## 2. Based on a random forest model

**Item 2.1**

Much like a voting process, with 100 trees, the final result indicates what percentage are suspected to be phishing sites.

## 3. Any other business (AOB)

**Item 3.1**

Find three to four similar websites—this might speed things up—and make some minor code adjustments.
Divide the tasks.
Demonstrate that the modifications improve query accuracy; even a 5% increase is a significant gain.
Both speed and work efficiency can also be enhanced.
