<template>
  <div class="da-page">
    <div class="da-hero">
      <div class="da-container">
        <span class="da-eyebrow">Account deletion</span>
        <h1>Delete your Gift Voice account</h1>
        <p class="da-sub">This permanently deletes your account and all data stored on our server.</p>
      </div>
    </div>

    <div class="da-body">
      <div class="da-container da-content">
        <h2>Option 1: Delete in the app</h2>
        <ol>
          <li>Open Gift Voice and go to <strong>Settings</strong>.</li>
          <li>Tap <strong>Delete account</strong> and confirm.</li>
        </ol>

        <h2>Option 2: Delete on this page</h2>
        <p>If you cannot open the app, sign in with the Google account you used in Gift Voice. Only the account owner can delete it.</p>

        <div class="da-card">
          <p v-if="!signedIn" class="da-note">Sign in with Google to confirm it is your account.</p>
          <div v-show="!signedIn" ref="gBtn" class="da-gbtn"></div>

          <div v-if="signedIn" class="da-confirm">
            <p><strong>Signed in as:</strong> {{ email }}</p>
            <label class="da-check">
              <input v-model="understood" type="checkbox" />
              <span>I understand that this permanently deletes my account and all my event, gift, plan and invitation data on the server. This cannot be undone.</span>
            </label>
            <button class="da-danger" :disabled="!understood || busy" @click="deleteAccount">
              {{ busy ? 'Deleting…' : 'Delete my account' }}
            </button>
          </div>

          <p v-if="message" :class="['da-msg', ok ? 'ok' : 'err']">{{ message }}</p>
        </div>

        <h2>What is deleted</h2>
        <ul>
          <li>Your account and sign-in link to Google.</li>
          <li>Events, gift records, wedding plans, guest lists and invitations stored on our server.</li>
          <li>Export files created by the app.</li>
        </ul>
        <p>Data stored only on your device is removed when you clear the app's storage or uninstall the app.</p>

        <h2>Guest accounts or no access to Google</h2>
        <p>If you used Gift Voice as a guest (without signing in), or you can no longer sign in, email
          <a href="mailto:contact.support@asctechsoft.com">contact.support@asctechsoft.com</a> from the address you used
          for your account, or include the device details. We will delete the data as required by law, within 30 days.</p>

        <p class="da-links">See also our <router-link to="/privacy/policy-giftvoiceai">Privacy Policy</router-link>.</p>
      </div>
    </div>
  </div>
</template>

<script>
// Web OAuth client ID (công khai). Backend xác minh token với audience này (GOOGLE_CLIENT_IDS).
const GOOGLE_WEB_CLIENT_ID = '589252278901-39mqs38nko59hgab3qmj4vlsoaut8p8u.apps.googleusercontent.com'
const API_BASE = 'https://giftflow-api.dspentertainment.cloud'

export default {
  name: 'GiftVoiceDeleteAccountPage',
  data() {
    return {
      idToken: '',
      email: '',
      signedIn: false,
      understood: false,
      busy: false,
      message: '',
      ok: false,
    }
  },
  mounted() {
    this.loadGoogle()
  },
  methods: {
    loadGoogle() {
      if (window.google?.accounts?.id) return this.initGoogle()
      const s = document.createElement('script')
      s.src = 'https://accounts.google.com/gsi/client'
      s.async = true
      s.onload = () => this.initGoogle()
      s.onerror = () => {
        this.message = 'Could not load Google sign-in. Check your connection, or use the email option below.'
      }
      document.head.appendChild(s)
    },
    initGoogle() {
      window.google.accounts.id.initialize({
        client_id: GOOGLE_WEB_CLIENT_ID,
        callback: (resp) => this.onCredential(resp),
      })
      window.google.accounts.id.renderButton(this.$refs.gBtn, { theme: 'outline', size: 'large', text: 'signin_with' })
    },
    onCredential(resp) {
      this.idToken = resp.credential
      try {
        const payload = JSON.parse(atob(resp.credential.split('.')[1].replace(/-/g, '+').replace(/_/g, '/')))
        this.email = payload.email || ''
      } catch {
        this.email = ''
      }
      this.signedIn = true
      this.message = ''
    },
    async deleteAccount() {
      if (!this.understood || !this.idToken) return
      this.busy = true
      this.message = ''
      try {
        const res = await fetch(`${API_BASE}/v1/account/delete-request`, {
          method: 'POST',
          headers: { 'Content-Type': 'application/json' },
          body: JSON.stringify({ id_token: this.idToken }),
        })
        if (res.ok) {
          this.ok = true
          this.message = 'Your account and data have been deleted.'
          this.signedIn = false
          this.idToken = ''
        } else if (res.status === 404) {
          this.ok = false
          this.message = 'No Gift Voice account was found for this Google account.'
        } else if (res.status === 429) {
          this.ok = false
          this.message = 'Too many attempts. Please wait a minute and try again.'
        } else {
          this.ok = false
          this.message = 'Could not delete the account. Please try again, or use the email option below.'
        }
      } catch {
        this.ok = false
        this.message = 'Network error. Please try again, or use the email option below.'
      } finally {
        this.busy = false
      }
    },
  },
}
</script>

<style scoped>
.da-page { min-height: 100vh; background: #f6f4fd; font-family: system-ui, -apple-system, sans-serif; }
.da-hero { background: linear-gradient(135deg, #7c5cf4, #4a2fc2); padding: 56px 24px 40px; color: #fff; }
.da-container { max-width: 820px; margin: 0 auto; }
.da-eyebrow { display: inline-block; background: rgba(255,255,255,0.15); font-size: 0.75rem; font-weight: 700; letter-spacing: 0.1em; text-transform: uppercase; padding: 4px 12px; border-radius: 999px; margin-bottom: 14px; }
.da-hero h1 { font-size: clamp(1.7rem, 4vw, 2.5rem); font-weight: 800; margin: 0 0 10px; }
.da-sub { margin: 0; opacity: 0.85; }
.da-body { padding: 40px 24px 80px; }
.da-content { background: #fff; border-radius: 24px; box-shadow: 0 22px 60px rgba(74,47,194,0.10); padding: 40px 44px; }
.da-content h2 { font-size: 1.3rem; color: #1a1538; margin: 28px 0 10px; padding-left: 12px; border-left: 3px solid #7c5cf4; }
.da-content p, .da-content li { font-size: 1.05rem; line-height: 1.7; color: #5f5b7a; }
.da-content a { color: #6a49e8; }
.da-card { background: #f6f4fd; border-radius: 16px; padding: 20px 22px; margin: 14px 0 22px; border: 1px solid rgba(106,73,232,0.12); }
.da-note { margin: 0 0 12px; }
.da-gbtn { min-height: 44px; }
.da-confirm p { margin: 0 0 12px; }
.da-check { display: flex; gap: 10px; align-items: flex-start; font-size: 0.98rem; color: #1a1538; margin-bottom: 16px; }
.da-danger { background: #c62828; color: #fff; border: 0; border-radius: 999px; padding: 12px 22px; font-weight: 700; font-size: 1rem; cursor: pointer; }
.da-danger:disabled { opacity: 0.45; cursor: not-allowed; }
.da-msg { margin: 14px 0 0; font-weight: 600; }
.da-msg.ok { color: #2e7d32; }
.da-msg.err { color: #c62828; }
.da-links { margin-top: 24px; }
@media (max-width: 640px) { .da-content { padding: 26px 20px; } }
</style>
