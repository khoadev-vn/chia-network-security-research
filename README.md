# Chia Network Shop — Client-Controlled Cart Parameter Reflection

**Independent Security Research · Web Application Security · Business Logic Analysis**

| Field | Details |
|---|---|
| Researcher | Khoa Dev (`khoadev-vn`) |
| Organization | Chia Network |
| Asset | Chia Network e-commerce shop — hostname withheld |
| Component | Shopping cart |
| Endpoint | `/cart` |
| Parameter examined | `price` |
| Research status | Observed behavior; security impact not confirmed |
| Disclosure status | Sanitized public research summary |

> **Research integrity note:** This report documents a concrete HTTP-response observation. It does not claim that the application accepts a client-controlled price during checkout, that a purchase can be made at an altered price, or that financial impact has been demonstrated.

---

## 1. Executive Summary

This research examines how an e-commerce cart endpoint handles a client-supplied `price` query parameter.

During testing, a request was sent to the cart endpoint with a custom value in the `price` parameter. The response contained a serialized application-state object identified as `__st`. Within that state, the `pageurl` field preserved the requested cart URL, including the supplied parameter.

The observed result supports a narrow, specific conclusion:

**The supplied `price` parameter was reflected in URL information stored in the response's serialized application state.**

The observation does not, by itself, show that the application used the supplied value as the product price, updated an authoritative cart total, or accepted a modified amount during checkout.

The security relevance is the trust boundary between client-controlled request data, client-visible application state, and server-authoritative commerce data. This report records the observed behavior and explains what remains unverified.

## 2. Finding at a Glance

### Finding: Client-supplied `price` parameter reflected in serialized cart state

| Attribute | Observation |
|---|---|
| Input location | Query parameter on the cart endpoint |
| Parameter name | `price` |
| Response behavior | Application response included serialized state |
| State object | `__st` |
| Relevant state field | `pageurl` |
| Observed value relationship | `pageurl` preserved the requested URL, including the supplied `price` parameter |
| Confirmed security impact | Not established |
| Suggested classification | Parameter reflection / state propagation; potential business-logic concern requiring validation |

### What was actually observed

1. A GET request was made to the cart endpoint with a client-supplied `price` query parameter.
2. The response was saved locally for inspection.
3. The response contained a serialized state object named `__st`.
4. The `pageurl` value inside that state represented the requested cart URL and retained the supplied `price` parameter.
5. The observed response did not show whether the parameter was used in backend price calculation or transaction processing.

This is the evidence-backed scope of the finding.

## 3. Technical Context

Web applications commonly preserve request URL information for routing, navigation, state restoration, analytics, or rendering.

A serialized state object can contain information derived from the current request. The presence of a query parameter in such an object may therefore be expected application behavior.

The security question is not simply whether the parameter appears in the response. The important question is whether a value controlled by the client crosses into a security-sensitive operation.

For an e-commerce cart, relevant layers include:

1. **Request layer:** The browser or HTTP client supplies URL parameters.
2. **Presentation/state layer:** The application may preserve request information in serialized state for rendering or navigation.
3. **Business-logic layer:** The application determines product prices, discounts, taxes, quantities, and cart totals.
4. **Transaction layer:** The server validates the final order amount before authorizing a purchase.

The observed evidence concerns the first two layers. It does not establish behavior in the business-logic or transaction layers.

## 4. Test Methodology

The test consisted of a limited HTTP GET request to the cart endpoint with a custom `price` query parameter.

The response body was written to a local file and inspected for the serialized application state.

### Test characteristics

- Request type: HTTP GET
- Application component: Shopping cart
- Input under observation: Client-supplied `price` query parameter
- Evidence examined: Response body and serialized state
- Relevant state field: `__st.pageurl`

The exact hostname, supplied parameter value, full request command, and raw response are intentionally omitted from this public version to reduce unnecessary exposure of target-specific details.

## 5. Evidence

The researcher observed a serialized state structure containing a URL-related field. The structure is represented below with sensitive values removed:

```text
__st = {
  ...,
  "pageurl": "[WITHHELD SHOP HOST]/cart?...&price=[REDACTED]",
  ...
}
```

### Evidence interpretation

The `pageurl` field preserved URL information from the request, including the name and presence of the custom parameter.

This supports the following statement:

> The application response reflected the client-supplied `price` parameter within URL information stored in serialized application state.

It does **not** support the stronger statement that:

> The application accepted the supplied value as the authoritative price of a product or order.

That distinction is central to this report.

## 6. Security Analysis

### 6.1 Parameter reflection

The supplied parameter appeared in a URL-related field in the response's serialized state.

Reflection can be benign. Applications often preserve the current URL as part of their normal routing and rendering behavior.

To establish a security issue from reflection, additional evidence would be needed to show an unsafe use of the reflected value, such as an injection context or an unintended security-sensitive state transition. No such impact is claimed here.

### 6.2 Client-controlled state versus trusted business data

The observation raises a design question: does the application keep client-controlled URL state separate from trusted commerce data?

A robust commerce design should treat query parameters as untrusted input. Product prices and order totals should be determined and validated using authoritative server-side records.

The existence of a `price` parameter in a URL does not prove that the server trusts it. The application may simply preserve the URL for navigation or display purposes.

### 6.3 Potential business-logic concern

If a commerce system were to use a client-controlled value as the authoritative price during order calculation or checkout, that could create a price-manipulation issue.

However, the evidence in this investigation does not demonstrate that behavior. It remains a hypothesis for the application owner to assess, not a confirmed vulnerability.

### 6.4 No demonstrated account or payment compromise

The observed response does not demonstrate account takeover, credential exposure, payment-data exposure, unauthorized order creation, or financial loss. These impacts are not attributed to this finding.

## 7. Impact Assessment

| Potential impact | Evidence status |
|---|---|
| Client-supplied parameter appears in serialized URL state | **Observed** |
| Client input is used as authoritative product price | Not demonstrated |
| Cart total changes because of the parameter | Not demonstrated |
| Checkout accepts a modified amount | Not demonstrated |
| Unauthorized purchase | Not demonstrated |
| Financial loss | Not demonstrated |
| Account takeover | Not demonstrated |
| Payment information exposure | Not demonstrated |

### Severity

No CVSS score or severity rating is assigned.

A severity rating would require evidence of a concrete security impact and a defensible attack scenario. The current evidence is limited to parameter reflection into serialized application state.

## 8. Recommended Defensive Review

The following checks are recommended for the application owner. They are defensive recommendations, not claims that the application currently fails these controls.

1. **Authoritative pricing:** Resolve product prices from trusted server-side product records.
2. **Untrusted client input:** Do not treat a query parameter or client-visible state as an authoritative price.
3. **Server-side cart calculation:** Recalculate cart totals on the server using validated product identifiers and quantities.
4. **Checkout validation:** Before order authorization, verify the product, quantity, currency, discounts, taxes, and final amount against trusted records.
5. **State separation:** Keep navigation and presentation state separate from financial business data.
6. **Safe output handling:** Encode and handle URL-derived values appropriately wherever they are rendered or incorporated into application state.
7. **Auditability:** Log and review mismatches between client-submitted cart information and server-calculated transaction values.

## 9. Scope and Responsible Disclosure

The hostname associated with the original observation was not listed among the eligible assets in the Chia Network bug bounty scope reviewed by the researcher.

The scope policy supplied for this research states that vulnerabilities found on clearly affiliated but unlisted Chia Network assets may be reported, but such reports are not eligible for bounty rewards or reputation points.

This repository therefore makes no claim of bounty eligibility, program acceptance, or endorsement by Chia Network.

This public write-up is intentionally sanitized. The original evidence should be retained privately and shared with the organization only through an appropriate reporting channel and in accordance with the applicable disclosure policy.

## 10. Limitations and Open Questions

This investigation is based on a limited HTTP response observation. It does not include evidence from an authorized end-to-end checkout validation or a confirmed backend pricing decision.

The following questions remain unanswered:

- Is the `price` parameter used only to preserve the requested URL?
- Does any client-visible state derived from this parameter influence cart presentation?
- Does the backend independently calculate and validate product prices?
- Are transaction totals recalculated from authoritative product and order records at checkout?

No further conclusions should be drawn until supported by evidence obtained through explicitly authorized testing or by the application owner's review.

## 11. Conclusion

The cart endpoint returned serialized application state containing URL information that preserved a client-supplied `price` parameter.

This is a concrete observation of **client-controlled URL parameter reflection into serialized application state**.

It highlights a relevant trust-boundary question for commerce applications, but does not prove server-side price manipulation or financial impact. The appropriate conclusion is therefore limited: the behavior was observed, its use in authoritative business logic remains unverified, and the application owner may wish to review the separation between client-controlled state and server-side pricing.

This report prioritizes accurate evidence, explicit limitations, and responsible disclosure over unsupported severity claims.

---

## Researcher

**Khoa Dev**  
GitHub: [@khoadev-vn](https://github.com/khoadev-vn)  
Research focus: Application Security · Web Security · Business Logic Security

## Disclaimer

This is an independent security research publication. It is not affiliated with, sponsored by, or endorsed by Chia Network.

This document is not authorization to test, access, or interact with any system. Testing should only be performed on assets for which explicit permission exists and in accordance with the applicable program rules.
