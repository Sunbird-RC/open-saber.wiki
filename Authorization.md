# Review

We are looking at the following scenarios:
1. Having an ability to restrict create/read/update/delete access to individual fields
2. Having an ability to define field ownership and having a consent based mechanism to access fields which one doesn't own. So, even though I may have read access, if the registry is enabling consent based access on that field, the system proceeds to negotiate consent and subsequently, if consent is available, provide data.
3. Having an ability to define an consent artifact. How the consent artifact is obtained is beyond the scope of this document.

## Bearer Consent
A combination of **Action** , **Fields** and **Filter** scope is **Bearer Consent**. So, anyone with the Bearer Consent, can execute the actions on the fields satisfying the filter, as mentioned in the Bearer Consent.

### Action

For an Entity, each Action would have one of the following:
- Create
- Read
- Update
- Delete

### Field Scope

An Entity definition consisted of various fields, with various nesting levels. However, an enumeration of such fields would indicate the target of the action scope. Wildcard such as "*" can be used to extend field scope within a nesting level. Without a wildcard, only the fields enumerated are under scope; nested fields would be un-reachable.

### Filter Scope

A filter query maybe used to further isolate the records which can be edited. So, a pseudo query would be 'school=DAVPS' which would mean that only entities having the school field populated as DAVPS, can be edited with the Bearer Consent having this filter.

### Sample

### Bearer Consent

```
{
    bearer_consent: 0cc175b9c0f1b6a831c399e269772661,
    scope: {
        action: [], \\ create, read, update, delete
        fields: [], \\ paths to fields
        filter: [], \\ query filters
    },
    metadata: {
        repeat: 10, \\ how many times
        start:  '26-12-2018', \\ start date
        end:    '26-12-2018', \\ end date
        rate:   5 \\ rate limit
    }
}
```

## Owner Consent

The Registry owner may decide to configure and delegate ownership of
- fields to certain Roles
- records to Entities being described in the Registry (e.g. Teacher)
If configured, and a third party attempts to access those fields via a Bearer Consent, an explicit digitally signed Owner Consent Artifact would be necessary to complete delivery of information as per the Request with Bearer Consent.

## Authorization Negotiation

![Venn Diagram](./assets/images/venn-diagram-consent.png)

The above Venn diagram should indicate the various sets of fields possible in a Registry.

For instance, in the diagram above, 
- the registry has fields: `a, b, c, d, e, f, g, h`
- the requester requested for: `b, c, d, e, f, g, h`
- the requester had bearer consent only for `c`, so `b` was an unauthorised access
- the requester needed consent from Owner 1 for `f and g`
- the requester needed consent from Owner 2 for `d and e`
- Owner 1 gave consent for both `f and g` requested
- Owner 2 gave consent only for `d` and rejected consent for `e`
- Field `a` and `h` did not need consent since they were not requested. So, they should also not be returned to the user.

## Sample

### Owner Consent

TBD

## Award of Consent

### Bearer Consent

Bearer Consent would be generated in the Registry and a reference would be expected in the JWT Access Token as a claim, provided by the Identity Provider in the system. After validating the Access Token and hence the identity and role, the bearer consent would be extracted and interpreted by the registry auth middleware. Each Bearer Consent may also have notion of (1) how many times the consent can be used, (2) an expiration date of consent (3) rate limiting the usage of consent.

#### Owner Consent

An Owner Consent Expectation object would be generated attached to any Request which needs owner consent. An Assertion would be scheduled. Award of Owner Consent would be provided by a Owner Consent Workflow. Once available, the assertion would succeed, and a callback would be performed to deliver asserted information.

## Synch / Async Considerations

Bearer Consent assertion can be synchronous. However, Owner Consent may need an asynchronous flow. Hence, the request object should contain a callback so that the Owner Consent Workflow can call it when Consent is available or rejected with data as appropriate.

## Auth Flow

### via App in the same domain

Following is a case where Registry is being accessed via an OAuth / OpenID Connect flow, where the IdP and App both belong to the same domain. 

![Single Domain Auth](./assets/images/AuthorizationFlowSingleDomain.png)

In this case the App is possibly been written to read the registry and overlay with extra domain data as an extra layer built on the Registry. However, it is important to note that the App belongs to the same domain and the implementer may decide that once a User is logged in the domain, she is also authorized to access the Registry provided the Registry supports her claim and the Registry configuration supports her Request (as per Consent mechanisms discussed above).

Note that the IdP performs an OAuth Delegation and uses OpenID Connect flow to issue an ID Token and Auth token (with claims) to the App which is used by the App to (1) create a Session and (2) transfer the ID and the claim respectively to the Registry whenever an access to the Registry is required in that Session. The App needs to handle cases where the Access Token is denied by the Registry.


