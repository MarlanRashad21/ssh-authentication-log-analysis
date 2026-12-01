# SSH Authentication Failure Detection & Log Analysis

## Project Overview

This project demonstrates security monitoring, authentication failure detection, and Linux log analysis within a controlled virtual lab environment. The objective was to simulate suspicious SSH authentication activity, investigate security events, and validate existing authentication controls.

## Lab Environment

- **Hypervisor:** Oracle VirtualBox
- **Source Machine:** Kali Linux (192.168.56.101)
- **Target Machine:** Ubuntu Linux (192.168.56.103)
- **Network Configuration:** Host-only adapter
- **Tools:** OpenSSH, journalctl, grep, Linux CLI

## 1. Authentication Failure Simulation

Initiated an SSH connection from Kali Linux to the Ubuntu server using the following command:

![Failed SSH Authentication](06-ssh-failed-authentication.png)

```bash
ssh marlan@192.168.56.103
```

Intentionally entered incorrect credentials three times to simulate suspicious authentication activity.

The server terminated the connection after reaching the configured maximum authentication attempts.

## 2. Security Log Investigation

Reviewed SSH service logs on the Ubuntu server using:

![SSH Authentication Logs](07-ssh-authentication-logs.png)


```bash
sudo journalctl -u ssh
```

Identified the following security events:

- Failed password attempts
- Authentication failures
- Maximum authentication attempts exceeded
- Forced SSH disconnection
- Source IP address and associated username

## 3. Targeted Log Filtering

Filtered SSH logs to isolate failed authentication events.

![Failed Login Filtering](08-ssh-failed-login-filter.png)

```bash
sudo journalctl -u ssh | grep -i "failed password"
```

This reduced unrelated log entries and allowed for focused investigation of suspicious authentication activity.

## 4. Investigation Findings

| Indicator | Finding |
|---|---|
| Source IP | 192.168.56.101 |
| Destination IP | 192.168.56.103 |
| Destination Port | TCP 22 |
| Target Account | marlan |
| Failed Attempts | 3 |
| Event Date | November 30, 2026 |
| Event Window | 23:22:57 - 23:23:12 |
| Outcome | Connection terminated |

The observed activity was consistent with simulated password guessing. The authentication limit successfully terminated the connection after three failed attempts.

## 5. Security Recommendations

- Implement SSH key-based authentication.
- Disable password authentication after validating key-based access.
- Monitor repeated authentication failures.
- Implement Fail2Ban or equivalent rate-limiting controls.
- Forward authentication logs to a centralized SIEM.
- Configure alerts for repeated failed login attempts.

## Skills Demonstrated

- Security event investigation
- Linux authentication log analysis
- Suspicious activity detection
- Incident triage
- Source IP identification
- Command-line log filtering
- Security control validation

## Conclusion

Successfully simulated and investigated SSH authentication failures within an isolated lab environment. Validated the effectiveness of configured authentication limits and demonstrated how Linux security logs can support SOC monitoring and incident investigations.
