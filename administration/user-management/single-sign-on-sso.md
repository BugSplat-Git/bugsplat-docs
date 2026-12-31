# Single Sign-On (SSO)

Enhance your organization's security and user management capabilities with our Single Sign-On (SSO) support. By integrating with third-party identity providers via SAML and OpenID Connect protocols, we provide a robust and secure authentication mechanism, tailored especially for larger enterprises.

SSO not only centralizes user management but also fortifies security by reducing the number of attack vectors and potential password vulnerabilities.&#x20;

In addition to SSO, BugSplat also supports federated authentication using Google or GitHub sign-in. This feature is available on all plans and is controlled by individual users. Organizations cannot use it to centralize user management.  Learn more [here](password-settings-and-reset-options).

## SSO Authentication&#x20;

To setup SSO, your corporate IT team needs the following information:

BugSplat's user pool ID is: `us-east-1_rZndGLwmO`

BugSplat's SSO domain prefix is [`https://cognito.bugsplat.com`](https://app.bugsplat.com/cognito/login) This means our SAML assertion endpoint is: [https://cognito.bugsplat.com/saml2/idpresponse](https://cognito.bugsplat.com/saml2/idpresponse)

Our SP urn is `urn:amazon:cognito:sp:us-east-1_rZndGLwmO`

BugSplat support will configure SSO for your organization when supplied with the SAML metadata document generated from your organization.  Please send this file to support@bugsplat.com.

Need help setting up your integration?  See the following instructions for some popular IdPs.  These links are shamelessly copied from the AWS Cognito docs.  They discuss both the IdP setup along with the Cognito setup.   (BugSplat will perform the Cognito setup on your behalf.)

* Active Directory Federation Services (ADFS):
  * [Building ADFS Federation for your Web App using Amazon Cognito User Pools](https://aws.amazon.com/blogs/mobile/building-adfs-federation-for-your-web-app-using-amazon-cognito-user-pools/)
  * [How do I set up AD FS as a SAML identity provider with an Amazon Cognito user pool?](https://aws.amazon.com/premiumsupport/knowledge-center/cognito-ad-fs-saml/)
* Auth0: [How do I set up Auth0 as a SAML identity provider with an Amazon Cognito user pool?](https://aws.amazon.com/premiumsupport/knowledge-center/auth0-saml-cognito-user-pool/)
* Microsoft Entra ID (formerly Azure Active Directory): [Setup Amazon Cognito User Pool with an Azure AD identity provider to perform single sign-on (SSO) authentication in mobile app](https://medium.com/@zippicoder/setup-aws-cognito-user-pool-with-an-azure-ad-identity-provider-to-perform-single-sign-on-sso-7ff5aa36fc2a)
* Centrify: [Adding and configuring a Custom SAML application](https://docs.centrify.com/Content/Applications/AppsCustom/AddConfigSAML.htm)
* G-Suite: [Set up your own custom SAML application](https://support.google.com/a/answer/6087519?hl=en)
*   Okta: [Okta as a SAML identity provider](https://repost.aws/knowledge-center/cognito-okta-saml-identity-provider)&#x20;

    * Your BugSplat SAML app should have the following settings:

    <figure><img src="../../.gitbook/assets/image (53).png" alt=""><figcaption></figcaption></figure>

    You must expose the following email address attribute and, optionally, the group attribute.

<figure><img src="../../.gitbook/assets/image (52).png" alt=""><figcaption></figcaption></figure>

* OneLogin: [How do I set up OneLogin as a SAML identity provider with an Amazon Cognito user pool?](https://aws.amazon.com/premiumsupport/knowledge-center/cognito-saml-onelogin/)
* PingFederate: [PingOne for Enterprise Administration Guide: Add or update a SAML application](https://docs.pingidentity.com/pingoneforenterprise/pingone_for_enterprise/p14e_add_update_saml_application.html)

Note:  SSO integration is included on the Studio and Enterprise plans, and Pro teams can add it for $75/mo. See the [Plans and Billing Overview](../billing/plans-and-billing-guide.md) for details.

## SSO Authorization

You can optionally provide access to BugSplat databases by associating groups with each user that match groups assigned to your BugSplat databases.  If no user groups are provided, users can authenticate with BugSplat but won't have access to any company databases until you add them using the [Database Users](https://app.bugsplat.com/v2/database/users) or [Company Manage Users](https://app.bugsplat.com/v2/company/users) pages.&#x20;

Groups provided by SSO are matched to groups defined for each of your databases on the Integrations/SSO page.  Each database has a group name for access and administration.

<figure><img src="../../.gitbook/assets/image (1) (1) (1) (1) (1) (1) (1) (1) (1) (1).png" alt=""><figcaption><p>SSO Group Definition</p></figcaption></figure>

For example, you might assign the Groups "BsAccess" and "BsAdmin" to each BugSplat database.  Then, users who should have administrator rights would be assigned to the "BsAdmin" role, and users who needed only regular access would be assigned the "BsAccess" role.

Note that the SSO groups are **not** copied automatically when creating a new database.  Access and Admin Group names must be configured separately for each new database.

If SSO Groups are provided to BugSplat, they will override any existing database access permissions as long as at least one of your databases is integrated with SSO.  At login time, a user's permissions are reset according to the group rules. &#x20;

After a user logs into BugSplat, you can view their updated access rules on the [Database Users](https://app.bugsplat.com/v2/database/users) or [Company Manage Users](https://app.bugsplat.com/v2/company/users) pages.  You may have to make the "SSO Groups" column visible to view this information.  These groups are updated even if no database is currently configured with SSO group association

To update the SSO Groups for a database, the current user must be a member of the specified 'Admin Group'.  This helps to prevent lockout during  SSO configuration. &#x20;

### Direct Sign-In Link

SSO users can skip the standard BugSplat login dialog (and thus avoid entering their email address) by saving a link with the following form:

`https://app.bugsplat.com/cognito/login?idp={your identity provider name}`

Replace {your identity provider name} with the name BugSplat support assigned to your identity provider when SSO was configured, e.g. `Acme.com`. Contact support@bugsplat.com if you don't know it.

The link sends users straight to your identity provider. If the name isn't recognized, users see the standard BugSplat login dialog instead.

### Contractors and Partners

The standard login dialog chooses an identity provider from the domain of the email address a user enters. BugSplat support registers your email domains with your identity provider when SSO is configured, and can add more on request.

Some users in your identity provider may have an email domain that can't be registered to it, such as contractors or partners whose company has its own BugSplat SSO integration. A domain can be registered to only one identity provider. These users should always sign in with your direct sign-in link, which works for any user in your identity provider, whatever their email domain.
