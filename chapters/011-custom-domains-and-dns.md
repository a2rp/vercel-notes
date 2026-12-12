# Chapter 011: Custom Domains and DNS

## What you will learn

A Vercel deployment gets a generated URL, but a public application often needs a domain such as `example.com`. This chapter introduces DNS, explains apex and subdomain records, and gives you a careful process for connecting a domain without disrupting email or other existing services.

## Domain names and DNS

A domain name is the human-readable address people type. The Domain Name System (DNS) helps direct that name to the service hosting the application. A DNS record is a rule describing what should happen for a particular name.

Two common names are:

- **Apex/root domain:** `example.com`
- **Subdomain:** `www.example.com`, `docs.example.com`, or `app.example.com`

The DNS record type depends on the name and the DNS provider. Vercel's setup flow shows the exact record values required for your project and domain. In general, Vercel's current guidance uses an A record for an apex domain and a CNAME record for a subdomain when you keep an external DNS provider. Follow the values shown in your dashboard; do not copy a record target from an old tutorial because platform targets can change.

## Add the domain to the right project

A reliable setup sequence is:

1. Confirm you own or control the domain and know which registrar/DNS provider manages it.
2. Select the correct Vercel team and project.
3. Add the domain in the project's Domains settings.
4. Read Vercel's domain verification and DNS instructions.
5. Add the requested records at your DNS provider, or deliberately move DNS to Vercel nameservers.
6. Wait for DNS changes to propagate and verify the domain status.
7. Confirm HTTPS works and test the application at the custom domain.

A domain can be assigned to a production deployment or, in supported setups, to a branch/custom environment. Make sure the domain's intended environment is clear. Do not attach a public customer domain to a temporary preview branch by accident.

If Vercel reports that the domain is already in use by another account, follow its ownership verification process, often involving a TXT record. Do not try to bypass ownership checks.

## Keep DNS with your current provider

You do not have to transfer a domain registration to Vercel to host the application there. You can keep registration and DNS management at your existing provider and add the records Vercel requests.

For a subdomain like `www.example.com`, the dashboard may ask for a CNAME record. For an apex name such as `example.com`, Vercel may request an A record or another supported setup method. The exact records shown for your domain are authoritative. Some DNS providers support ALIAS/ANAME-like behavior; use the provider's current documentation if the recommended apex option is unavailable.

When changing a record, check for conflicting existing records with the same name. An old A or CNAME record can cause the domain to point somewhere else. Preserve records used by email, verification, or other services unless you intentionally plan to change them.

## Use Vercel nameservers

Another option is to delegate DNS management by changing the domain's nameservers at the registrar to Vercel's nameservers. This lets Vercel manage DNS records for the domain. The nameserver names and exact setup instructions are shown in Vercel's documentation and dashboard.

This is a broader change than adding one A or CNAME record. Before changing nameservers, copy or inventory every record you need to keep, including MX records for email, TXT records for verification and email security, and records for other subdomains. Recreate them in the new authoritative DNS zone. Nameserver changes can take time to propagate, and Vercel's documentation notes that this can take up to 48 hours in some cases.

Do not change nameservers casually during a production migration. Plan the change, preserve required DNS records, and verify email and all important subdomains afterward.

## DNS propagation and verification

DNS changes are not always visible everywhere at the same moment. Recursive resolvers and devices may cache previous answers until their time-to-live (TTL) expires. Vercel can show whether it has detected the required records. You can also query DNS using trusted tools, but a third-party checker is only a view of resolver results, not a substitute for the dashboard's domain status.

After Vercel verifies DNS, allow time for certificate provisioning and confirm that the domain loads over HTTPS. Test both the apex and `www` name if you use both. Decide which one is canonical and configure a redirect so search engines and users do not see duplicate versions unintentionally.

## Example: point `www.example.com` to Vercel

Assume your site is already deployed and you want `www.example.com` to serve it while your email remains with another provider. Add `www.example.com` to the correct Vercel project. Copy the CNAME name and target shown in the Vercel dashboard into your current DNS provider. Keep existing MX and email TXT records unchanged. Wait for verification, then open the domain over HTTPS and test a few routes. If you also add `example.com`, configure the desired redirect between the apex and `www` forms.

## Common mistakes

- **Wrong project:** The domain was added to a different team's project. Verify the workspace and project before editing DNS.
- **Using stale DNS values:** Follow the values displayed for your actual domain, not a copied IP/target from a post.
- **Replacing all DNS records:** This can interrupt email or other services. Change only what is needed and preserve unrelated records.
- **Conflicting A/CNAME records:** Remove or update conflicting records for the same name according to your DNS provider's rules.
- **Expecting instant propagation:** Caches can delay visibility after a record change.
- **Forgetting HTTPS:** Confirm the certificate is active and test the `https://` URL.
- **Leaving apex and www inconsistent:** Decide which name is canonical and configure the other to redirect where appropriate.

## Exercises (with answers)

### Exercise 1: Identify the hostname

Is `shop.example.com` an apex domain or a subdomain?

**Answer:** It is a subdomain of `example.com`.

### Exercise 2: Keep email working

You plan to point a website domain at Vercel. Which DNS records should you avoid deleting without review?

**Answer:** Email-related MX records, email-security TXT records such as SPF/DKIM/DMARC, and any records used by other services or subdomains. Inventory the DNS zone before edits.

### Exercise 3: Apex setup

Vercel asks you to add an A record for `example.com`. Where should you get the record value?

**Answer:** From the Vercel dashboard's setup instructions for that domain/project. Do not rely on a value copied from an unrelated guide.

### Exercise 4: Name server migration

Why is switching nameservers more consequential than adding one subdomain CNAME record?

**Answer:** Nameserver delegation changes which DNS provider is authoritative for the whole zone. Required records for email, verification, and every other hostname must be recreated at the new provider.

## Challenge: plan a low-risk domain cutover

A company wants `www.acme.example` to use a Vercel site while email continues through its existing mail service. Write a safe migration plan.

**One possible answer:** Confirm the correct Vercel project and add `www.acme.example` in its domain settings. Record the exact CNAME target Vercel provides. Inventory the existing DNS zone and identify email MX/TXT records and other hostnames. Add or update only the `www` CNAME at the current DNS provider, preserving mail records. Wait for Vercel to verify, then test HTTPS, page routes, and assets. If the apex domain should also work, add it separately using the Vercel-recommended record and set a canonical redirect. Verify email delivery and all other services after the change.

## Key takeaways

- DNS connects a readable domain name to the service that should answer it.
- Add the domain to the correct Vercel project, then use the exact records shown for it.
- Apex and subdomain names can require different record types.
- Preserve email and verification records during DNS changes.
- Nameserver migration changes the authoritative DNS provider for the whole zone; plan and verify it carefully.

## Official references

- [Add and configure a custom domain](https://vercel.com/docs/domains/working-with-domains/add-a-domain)
- [Working with domains](https://vercel.com/docs/domains/working-with-domains)
- [Managing DNS records](https://vercel.com/docs/domains/managing-dns-records)
- [Working with nameservers](https://vercel.com/docs/domains/working-with-nameservers)
- [Troubleshooting domains](https://vercel.com/docs/domains/troubleshooting)
