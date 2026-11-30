# Lab 26 – Monitor and Manage Security Posture with Identity Secure Score

## Objective

Use Microsoft Entra Identity Protection's Identity Secure Score to review identity security posture and implement an identity-focused improvement action through Conditional Access.

## Environment

- Microsoft Entra admin center: https://entra.microsoft.com
- Tenant: non-production Microsoft Entra tenant
- Administrator: Global Administrator
- Policy name used: `user-high risk`
- Test administrator exclusion: `MOD Administrator` (the administrator account used for this lab)

## Exercise 1 – Use Identity Secure Score to monitor and manage identity security posture

### Task 1 – Review Identity Secure Score and improvement actions

Opened **Entra ID → Identity Secure Score** and reviewed the score, score history, recommendation categories, and available recommendations.

Observed dashboard values during the lab session:

| Dashboard item | Observed value |
|---|---:|
| Identity Secure Score | 56.64% |
| Total recommendations | 14 |
| Security recommendations | 12 |
| Best practice recommendations | 2 |
| Microsoft Defender for Identity recommendations | 0 |
| Recommendations found in the list | 12 |

The recommendation **Protect all users with a user risk policy** was selected for the improvement action. The dashboard showed Microsoft Entra ID P2 as the required license for this recommendation.

The score is a point-in-time observation and can change as the tenant configuration and recommendation calculations change.

### Task 2 – Execute an improvement action

Created a Conditional Access policy based on the **Protect all users with a user risk policy** recommendation.

| Policy setting | Configured value |
|---|---|
| Policy name | `user-high risk` |
| Users included | All users |
| Users excluded | MOD Administrator |
| Target resources | All resources (formerly All cloud apps) |
| User risk | High and Medium |
| Network | Not configured |
| Sign-in risk | Not configured |
| Insider risk | Not configured |
| Grant controls | Require risk remediation; require authentication strength using Phishing-resistant MFA |
| Session | Left at default |
| Enable policy | Report-only |

The administrator account was excluded because it is the MOD Administrator account used to administer the tenant. The policy was created and appeared in the Conditional Access policy list with state **Report-only**.

**Safety note:** The policy was intentionally left in Report-only. It was not enabled for enforcement. The policy list screenshot confirms creation and Report-only state; the detailed configuration screenshots document the setup flow.

## Validation results

- Identity Secure Score dashboard opened and reviewed.
- Score history and recommendation categories reviewed.
- The user-risk protection recommendation opened.
- A Conditional Access policy was created with all users included and the MOD Administrator account excluded.
- High and Medium user-risk levels were selected.
- Risk remediation and Phishing-resistant MFA were configured as grant controls.
- Policy state was left as **Report-only** and verified in the policy list.

## Evidence

See [screenshots/README.md](./screenshots/README.md) for the eight-image evidence index. The eight redacted PNG screenshots are packaged in the local evidence archive `Lab-26-Identity-Secure-Score-Screenshots.zip`; the binary PNG files and ZIP are not uploaded to this repository.

## Security considerations and limitations

- Report-only mode evaluates policy impact without enforcing the grant controls. It is suitable for reviewing expected impact before considering enforcement.
- Do not remove the administrator exclusion or change the policy to On without a deliberate lockout-risk review and a tested emergency-access strategy.
- The 56.64% score is the value observed during this lab, not a permanent tenant score.
- This lab documents the policy creation and Report-only state. It does not claim that a genuine High or Medium user-risk event was generated or remediated.

## Completion

**Status: Completed.** Identity Secure Score was reviewed, the recommended user-risk Conditional Access policy was created, and its Report-only state was verified.
