# Hola

## Troubleshooting: "Contact your admin" error when using Claude Opus in GitHub Copilot (Visual Studio)

If you see a **"Contact your admin"** message when trying to use **Claude Opus** in Visual Studio with GitHub Copilot, this is typically an account or organization permissions issue. Below are the steps to resolve it.

### Common Causes

1. **Organization policy restrictions** – Your organization admin may not have enabled access to Claude (Anthropic) models in the Copilot policy settings.
2. **Copilot subscription plan** – Claude Opus may not be available on your current GitHub Copilot plan. It requires **GitHub Copilot Enterprise** or **GitHub Copilot Pro**.
3. **Model access not enabled** – Even with the right plan, your admin needs to explicitly enable third-party model access (including Anthropic Claude) in the organization's Copilot settings.

### How to Fix

1. **Check your Copilot subscription**
   - Go to [github.com/settings/copilot](https://github.com/settings/copilot) and verify your plan includes access to premium models.

2. **Ask your organization admin to enable Claude models**
   - The organization admin should go to **Organization Settings → Copilot → Policies** and ensure that:
     - **Copilot Chat** is enabled.
     - **Third-party model access** (including Anthropic Claude) is allowed.

3. **Verify your Visual Studio setup**
   - Make sure you are using the latest version of Visual Studio with the GitHub Copilot extension updated.
   - Sign out and sign back in to your GitHub account in Visual Studio to refresh your permissions.

4. **Contact your organization admin**
   - If you are part of an organization, reach out to your admin and ask them to review the Copilot model access policies.

5. **Contact GitHub Support**
   - If the issue persists after verifying the above, reach out to [GitHub Support](https://support.github.com/) for further assistance.