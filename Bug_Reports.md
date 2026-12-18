\# CodeZero – Bug Reports and Observations



\## BR-01: OpenRouter Daily Usage Limit



\*\*Category:\*\* External AI Provider / Availability



\*\*Observation:\*\* CodeZero displayed an OpenRouter daily usage limit message when attempting to continue AI-based repository analysis.



\*\*Expected Result:\*\* The application should handle provider quota exhaustion gracefully and display a clear error message.



\*\*Actual Result:\*\* OpenRouter returned a daily usage limit error, preventing further AI requests.



\*\*Status:\*\* Blocked – Requires further testing.



\*\*Evidence:\*\* Provider limit was observed during prior CodeZero repository analysis. No screenshot file is saved in Evidence/.



\## Additional Observations



1\. Repository exploration was successful.

2\. Route registration analysis was performed.

3\. Dependency injection analysis was performed.

4. Middleware, exception, lifespan, WebSocket, OpenAPI, and Swagger behavior was verified through focused pytest runs.

5. No confirmed FastAPI code defect was identified in the completed source and test verification.

6. TC04, TC06, TC07, TC09-TC24, and TC25 remain blocked or unavailable for CodeZero AI-response verification because the provider quota is exhausted. FastAPI pytest/source evidence for these scenarios is not CodeZero test evidence.



**Note:** These are observations, not confirmed application defects. External provider quota exhaustion is not classified as a FastAPI or CodeZero code bug.

## External Limitations

### EL-01: CodeZero AI Provider Connectivity

**Category:** External AI Provider / Environment

**Observation:** OpenRouter's free-daily quota is exhausted. No alternate provider credential or CodeZero application/provider configuration is available in D:\Code0_QA.

**Scope affected:** TC04, TC06, TC07, TC09-TC24, and the provider handling portion of TC25.

**Status:** Blocked; no payment or API credential requested.

**Evidence:** Environment and local-provider checks found no OpenRouter/OpenAI/Anthropic variables, no local CodeZero process or configuration, and the only common web listener on port 8080 belongs to Oracle TNSLSNR.

