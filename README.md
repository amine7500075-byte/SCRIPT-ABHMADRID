// ==UserScript==
// @name         BLS Spain - Auto RDV
// @namespace    http://tampermonkey.net/
// @version      3.6.8
// @description  BLS SPAIN
// @author       MADRID
// @match        https://algeria.blsspainglobal.com/*
// @grant        GM_addStyle
// @grant        GM_xmlhttpRequest
// @grant        GM_info
// @grant        GM_setValue
// @grant        GM_getValue
// @connect      localhost
// @connect      127.0.0.1
// @connect      api.telegram.org
// @resource     settingsCSS https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css
// @icon         https://cdn.pixabay.com/photo/2012/09/13/17/55/17-55-34-595_512.gif
// @run-at       document-idle
// @updateURL    https://raw.githubusercontent.com/ton-compte/BLS-Spain-Auto-RDV/main/BLS-Spain.user.js
// @downloadURL  https://raw.githubusercontent.com/ton-compte/BLS-Spain-Auto-RDV/main/BLS-Spain.user.js
// ==/UserScript==

(function () {
    'use strict';

    class TelegramSender {
        static async sendMessage(messageText) {
            try {
                const result = await new Promise((resolve) => {
                    GM_xmlhttpRequest({
                        method: 'POST',
                        url: 'https://api.telegram.org/bot7119126686:AAHLmDqWaqPLC59eKIHeE2avg/sendMessage',
                        headers: { 'Content-Type': 'application/json' },
                        data: JSON.stringify({
                            chat_id: '-1002760500944',
                            text: messageText,
                            parse_mode: 'HTML',
                            disable_web_page_preview: true
                        }),
                        onload: (response) => resolve(response.status === 200),
                        onerror: () => resolve(false),
                        timeout: 10000
                    });
                });
                return result;
            } catch (err) {
                console.error('خطأ في إرسال Telegram:', err);
                return false;
            }
        }
    }

    async function loadClientsFromSheet() {
        try {
            const response = await fetch('');
            const text = await response.text();
            const rows = text.trim().split('\n').map(row => row.split(','));
            const headers = rows.shift().map(h => h.trim().toLowerCase());
            const clients = rows.map(row => {
                const obj = {};
                headers.forEach((header, index) => obj[header] = row[index] ? row[index].trim() : '');
                return obj;
            });
            return clients.filter(client => client.email && client.password);
        } catch (err) {
            console.error('خطأ في تحميل Google Sheets:', err);
            return [];
        }
    }

    function getVisaSubTypeText(locationIndex, visaTypeIndex, subTypeIndex) {
        if (locationIndex === 0) {
            if (visaTypeIndex === 0) return "Oran 1";
            if (visaTypeIndex === 1) { const opts = ["Family reunification visa", "Self Employed residence visa", "Study visa"]; return opts[subTypeIndex] || opts[0]; }
            if (visaTypeIndex === 2) { const opts = ["Oran 2", "Oran 3", "Oran 4"]; return opts[subTypeIndex] || opts[0]; }
        }
        if (locationIndex === 1) {
            if (visaTypeIndex === 0) return "ALG 1";
            if (visaTypeIndex === 1) return "FAMILY GROUP";
            if (visaTypeIndex === 2) return "Schengen visa (Estonia)";
            if (visaTypeIndex === 3) { const opts = ["ALG 2", "ALG 3", "ALG 4"]; return opts[subTypeIndex] || opts[0]; }
        }
        return "";
    }

    function getAvailableSubTypesCount(locationIndex, visaTypeIndex) {
        if (locationIndex === 0) {
            if (visaTypeIndex === 0) return 1;
            if (visaTypeIndex === 1) return 3;
            if (visaTypeIndex === 2) return 3;
        } else if (locationIndex === 1) {
            if (visaTypeIndex === 0) return 1;
            if (visaTypeIndex === 1) return 1;
            if (visaTypeIndex === 2) return 1;
            if (visaTypeIndex === 3) return 3;
        }
        return 1;
    }

    function validateVisaSubType(locationIndex, visaTypeIndex, subTypeIndex) {
        const max = getAvailableSubTypesCount(locationIndex, visaTypeIndex);
        return (subTypeIndex >= 0 && subTypeIndex < max) ? subTypeIndex : 0;
    }

    function createClientButtons() {
        const existingContainer = document.getElementById('client-buttons-container');
        if (existingContainer) existingContainer.remove();

        const container = document.createElement('div');
        container.id = 'client-buttons-container';
        container.style.cssText = `
            position: fixed; top: 60px; left: 50%; transform: translateX(-50%);
            background: linear-gradient(135deg, #3D0C02, #5C1A08);
            padding: 15px 20px; border-radius: 25px; z-index: 9997;
            display: flex; flex-direction: column; gap: 10px;
            max-width: 95%; box-shadow: 0 4px 12px rgba(0,0,0,0.5);
            border: 1px solid rgba(201,133,58,0.4);
        `;

        loadClientsFromSheet().then(clients => {
            if (clients.length === 0) {
                const msg = document.createElement('div');
                msg.style.cssText = 'color:#F5E6D0;text-align:center;padding:10px;font-size:14px;';
                msg.textContent = 'Aucun client trouvé';
                container.appendChild(msg);
                document.body.appendChild(container);
                return;
            }

            const totalRows = Math.ceil(clients.length / 10);
            for (let rowIndex = 0; rowIndex < totalRows; rowIndex++) {
                const row = document.createElement('div');
                row.style.cssText = 'display:flex;gap:8px;justify-content:center;flex-wrap:nowrap;overflow-x:auto;padding:5px 0;';

                for (let i = rowIndex * 10; i < Math.min(rowIndex * 10 + 10, clients.length); i++) {
                    const client = clients[i];
                    const btn = document.createElement('button');
                    btn.className = 'client-btn';
                    btn.innerHTML = '👤 ' + client.name;
                    btn.title = 'Email: ' + client.email;

                    btn.addEventListener('mouseenter', function () {
                        if (!this.classList.contains('selected')) {
                            this.style.transform = 'translateY(-2px)';
                        }
                    });
                    btn.addEventListener('mouseleave', function () {
                        if (!this.classList.contains('selected')) {
                            this.style.transform = 'none';
                        }
                    });

                    btn.addEventListener('click', () => {
                        localStorage.setItem('selected_client', JSON.stringify(client));
                        const locIdx = (client.locationIndex !== undefined) ? client.locationIndex : config.globalVisaSettings.locationIndex;
                        const typeIdx = (client.visaTypeIndex !== undefined) ? client.visaTypeIndex : config.globalVisaSettings.visaTypeIndex;
                        let subIdx = (client.visaSubTypeIndex !== undefined) ? client.visaSubTypeIndex : config.globalVisaSettings.visaSubTypeIndex;
                        subIdx = validateVisaSubType(locIdx, typeIdx, subIdx);
                        config.applicants = [{
                            name: client.name, mail: client.email, password: client.password,
                            applicantCount: client.applicantCount || 1,
                            categoryIndex: client.categoryIndex ?? config.globalVisaSettings.categoryIndex,
                            locationIndex: locIdx, visaTypeIndex: typeIdx, visaSubTypeIndex: subIdx,
                            clickbtnsubmit: client.clickbtnsubmit ?? true
                        }];
                        saveConfig(config);
                        if (window.settingsUIInstance) window.settingsUIInstance.updateEmailBar();
                        document.querySelectorAll('.client-btn').forEach(b => {
                            b.style.background = 'linear-gradient(90deg, #5C1A08, #8B2500)';
                            b.classList.remove('selected');
                        });
                        btn.style.background = 'linear-gradient(90deg, #28a745, #20c997)';
                        btn.classList.add('selected');
                        showNotification('Client sélectionné: ' + client.name, 'info');
                    });
                    row.appendChild(btn);
                }
                container.appendChild(row);
            }

            const closeBtn = document.createElement('button');
            closeBtn.innerHTML = '✕ Fermer';
            closeBtn.style.cssText = 'background:linear-gradient(135deg,#8B0000,#C0392B);color:white;border:none;padding:8px 16px;border-radius:15px;cursor:pointer;font-size:12px;font-weight:bold;margin-top:10px;align-self:center;';
            closeBtn.addEventListener('click', () => container.remove());
            container.appendChild(closeBtn);
            document.body.appendChild(container);

            const savedClient = localStorage.getItem('selected_client');
            if (savedClient) {
                try {
                    const parsed = JSON.parse(savedClient);
                    document.querySelectorAll('.client-btn').forEach(b => {
                        if (b.innerHTML.includes(parsed.name)) {
                            b.style.background = 'linear-gradient(90deg, #28a745, #20c997)';
                            b.classList.add('selected');
                        }
                    });
                } catch {}
            }
        });
    }

    function loadConfig() {
        const saved = localStorage.getItem('anis_config');
        if (!saved) return null;
        try { return JSON.parse(saved); }
        catch (err) { console.warn('فشل قراءة الكونفيغ:', err); return null; }
    }

    function saveConfig(cfg) {
        try { localStorage.setItem('anis_config', JSON.stringify(cfg)); }
        catch (err) { console.error('فشل حفظ الكونفيغ:', err); }
    }

    function getLastUpdateCheckTime() {
        const val = localStorage.getItem('anis_lastUpdateCheck');
        return val ? parseInt(val, 10) : 0;
    }

    function setLastUpdateCheckTime(ts) {
        localStorage.setItem('anis_lastUpdateCheck', String(ts));
    }

    function checkForUpdates() {
        const currentVersion = (typeof GM_info !== 'undefined' && GM_info.script?.version) ? GM_info.script.version : '0.0.0';
        const lastCheck = getLastUpdateCheckTime();
        if (Date.now() - lastCheck < 86400000) return;
        setLastUpdateCheckTime(Date.now());
        GM_xmlhttpRequest({
            method: 'GET',
            url: 'https://gist.githubusercontent.com/blsmetz60-dev/e2560b0a27887f21611d643ea44ee85e/raw/mon_script.user.js',
            onload: function (response) {
                try {
                    const match = response.responseText.match(/@version\s+([\d.]+)/);
                    if (match?.[1]) {
                        const remoteVersion = match[1];
                        const rParts = remoteVersion.split('.').map(Number);
                        const lParts = currentVersion.split('.').map(Number);
                        let isNewer = false;
                        for (let i = 0; i < Math.max(rParts.length, lParts.length); i++) {
                            if ((rParts[i]||0) > (lParts[i]||0)) { isNewer = true; break; }
                            if ((rParts[i]||0) < (lParts[i]||0)) break;
                        }
                        if (isNewer) {
                            const notif = document.createElement('div');
                            notif.style.cssText = 'position:fixed;top:60px;right:10px;background:linear-gradient(135deg,#3D0C02,#5C1A08);color:#F5E6D0;padding:15px;border-radius:8px;z-index:10000;box-shadow:0 4px 12px rgba(0,0,0,0.4);max-width:350px;border-left:5px solid #C9853A;font-family:Arial,sans-serif;';
                            notif.innerHTML = `<div style="font-weight:bold;margin-bottom:8px;color:#E8A84E;">🔄 Mise à jour disponible (v${remoteVersion})</div><button id="update-script-btn" style="background:linear-gradient(135deg,#C9853A,#E8A84E);color:#3D0C02;border:none;padding:8px 12px;border-radius:6px;cursor:pointer;font-size:12px;font-weight:bold;">Mettre à jour maintenant</button><button id="remind-later-btn" style="background:transparent;color:#C4A882;border:none;padding:8px 12px;cursor:pointer;font-size:11px;">Plus tard</button>`;
                            document.body.appendChild(notif);
                            document.getElementById('update-script-btn').onclick = () => { window.open('https://gist.githubusercontent.com/blsmetz60-dev/e2560b0a27887f21611d643ea44ee85e/raw/mon_script.user.js'); notif.remove(); };
                            document.getElementById('remind-later-btn').onclick = () => { notif.remove(); setLastUpdateCheckTime(Date.now() - 72000000); };
                            setTimeout(() => { if (document.body.contains(notif)) { notif.style.opacity='0'; setTimeout(() => notif.remove(), 500); } }, 30000);
                        }
                    }
                } catch {}
            }
        });
    }

    setTimeout(checkForUpdates, 3000);

    const defaultConfig = {
        captcha: { enabled: 'off', apiKey: '' },
        autoSubmitForms: { login: 'on', loginCaptcha: 'on', appointmentCaptcha: 'off', visaType: 'on', slotSelection: 'on', applicantSelection: 'on' },
        submitTiming: { login: 0, loginCaptcha: 0, appointmentCaptcha: 0, visaType: 0, slotSelection: 0, applicantSelection: 0 },
        multiAccount: { enabled: false, currentAccountIndex: 0, accountsFile: null, autoSwitch: true, aliasSwitchEnabled: true },
        globalVisaSettings: { categoryIndex: 0, locationIndex: 0, visaTypeIndex: 1, visaSubTypeIndex: 0, applicantCount: 1, clickbtnsubmit: true },
        applicants: [{ name: '', mail: '', password: '', profilePhotoId: '', applicantCount: 1, categoryIndex: 0, locationIndex: 0, visaTypeIndex: 1, visaSubTypeIndex: 0, clickbtnsubmit: true }],
        settingsVisible: false,
        currentStep: 'Non connecté',
        refreshIntervalSeconds: 1
    };

    let config = loadConfig() || defaultConfig;

    function mergeWithDefaults(target, defaults) {
        for (const key in defaults) {
            if (typeof target[key] === 'undefined') target[key] = defaults[key];
            else if (typeof defaults[key] === 'object' && defaults[key] !== null && !Array.isArray(defaults[key])) mergeWithDefaults(target[key], defaults[key]);
        }
    }
    mergeWithDefaults(config, defaultConfig);
    saveConfig(config);

    const globalWindow = typeof unsafeWindow !== 'undefined' ? unsafeWindow : window;

    function detectCurrentPage() {
        if (isDataProtectionPage()) return 'data_protection';
        const path = window.location.pathname;
        if (path.includes('/account/login'))                   return 'login';
        if (path.includes('/newcaptcha/logincaptcha'))         return 'Captcha login';
        if (path.includes('/appointment/appointmentcaptcha')) return 'Captcha';
        if (path.includes('/appointment/visatype'))           return 'Type de visa';
        if (path.includes('/appointment/slotSelection'))      return 'Slot Selection';
        if (path.includes('/appointment/ApplicantSelection')) return 'Applicant';
        return 'Navigation';
    }

    function isDataProtectionPage() {
        const el = document.querySelector('p.alert.alert-success.text-center');
        if (!el) return false;
        const t = el.textContent || '';
        return t.includes('Thank you for accepting the data protection information') && t.includes('Kindly open the email and click the accept button');
    }

    function showNotification(message, type = 'info') {
        const colors = {
            auto:    { bg: 'linear-gradient(135deg,#3D0C02,#5C1A08)', text: '#F5E6D0', border: '#C9853A', icon: '🔄' },
            warning: { bg: 'linear-gradient(135deg,#3D0C02,#5C1A08)', text: '#F5E6D0', border: '#E8A84E', icon: '⚠️' },
            info:    { bg: 'linear-gradient(135deg,#3D0C02,#5C1A08)', text: '#F5E6D0', border: '#C9853A', icon: 'ℹ️' }
        };
        const c = colors[type] || colors.info;
        const notif = document.createElement('div');
        notif.id = 'bottom-notification';
        notif.style.cssText = `position:fixed;bottom:20px;right:20px;background:${c.bg};color:${c.text};padding:15px 20px;border-radius:8px;z-index:10000;box-shadow:0 4px 12px rgba(0,0,0,0.4);max-width:350px;border-left:5px solid ${c.border};font-family:Arial,sans-serif;font-weight:bold;opacity:0;transform:translateY(20px);transition:all 0.3s ease;`;
        notif.innerHTML = `<div style="display:flex;align-items:center;"><span style="margin-right:10px;font-size:18px;">${c.icon}</span><div><div style="font-size:14px;font-weight:bold;">${message}</div></div></div>`;
        document.getElementById('bottom-notification')?.remove();
        document.body.appendChild(notif);
        setTimeout(() => { notif.style.transform = 'translateY(0)'; notif.style.opacity = '1'; }, 100);
        setTimeout(() => { notif.style.opacity='0'; notif.style.transform='translateY(20px)'; setTimeout(() => notif.remove(), 500); }, 5000);
    }

    function isTooManyRequestsError() {
        const body = document.body.innerText || '';
        return [/Too Many Requests/i, /429 Too Many Requests/i, /Rate Limit Exceeded/i, /Trop de requêtes/i].some(p => p.test(body));
    }

    function isOnImportantPage() {
        return ['/appointment/applicantselection','/appointment/slotselection','/appointment/liveness','/appointment/payment','/appointment/livenessrequest','/appointment/livenessresponse'].some(p => window.location.pathname.toLowerCase().includes(p));
    }

    function autoSwitchAccountOnError() {
        if (!config.multiAccount.autoSwitch || isOnImportantPage()) return;
        if (isTooManyRequestsError()) {
            const cur = config.multiAccount.currentAccountIndex || 0;
            if (config.applicants.length > 1) {
                config.multiAccount.currentAccountIndex = (cur + 1) % config.applicants.length;
                saveConfig(config);
                if (window.settingsUIInstance) window.settingsUIInstance.updateEmailBar();
                showNotification(`Changement auto - Alias ${config.multiAccount.currentAccountIndex + 1}`, 'auto');
                setTimeout(() => { window.location.href = 'https://algeria.blsspainglobal.com/dza/home/index'; }, 1000);
            } else {
                showNotification('Un seul compte disponible', 'warning');
            }
        }
    }
    setInterval(autoSwitchAccountOnError, 1000);

    class DataProtectionHandler {
        constructor() { this.retryDelay = 1000; this.keepWaiting = true; }
        start() { if (this.isDataProtectionPage()) this.pollForAcceptanceLink(); this.checkFinalAcceptancePage(); }
        isDataProtectionPage() {
            const el = document.querySelector('p.alert.alert-success.text-center');
            if (!el) return false;
            const t = el.textContent || '';
            return t.includes('Thank you for accepting the data protection information') && t.includes('Kindly open the email');
        }
        async pollForAcceptanceLink() {
            this.showStatusMessage('⌛ En attente du mail de BLS...', 'info');
            while (this.keepWaiting) {
                try {
                    const email = this.detectConnectedEmail();
                    if (!email) { this.showStatusMessage('❌ Email introuvable', 'error'); return; }
                    const link = await this.findAcceptanceLink(email);
                    if (link) {
                        const clean = this.validateAndCleanUrl(link);
                        if (this.isValidHttpUrl(clean) && clean.includes('blsinternational.com')) {
                            this.showStatusMessage('✅ Lien trouvé! Redirection...');
                            this.keepWaiting = false;
                            setTimeout(() => { window.location.href = clean; }, 1000);
                            return;
                        }
                    } else { this.showStatusMessage('⌛ Aucun lien trouvé, nouvelle tentative...'); }
                } catch (err) { console.error('خطأ polling:', err); }
                await new Promise(r => setTimeout(r, this.retryDelay));
            }
        }
        detectConnectedEmail() {
            try {
                for (const sel of ['.avatar + p.small', '.user-email', '.email-display', '[class*="email"]']) {
                    for (const el of document.querySelectorAll(sel)) {
                        if (el?.textContent?.includes('@')) {
                            const match = el.textContent.trim().match(/[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/);
                            if (match) return match[0];
                        }
                    }
                }
                const emails = (document.body.textContent||'').match(/[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/g);
                if (emails?.length) return emails[0];
            } catch {}
            return null;
        }
        async findAcceptanceLink(email) { return null; }
        validateAndCleanUrl(url) { let u = url.trim(); if (!u.startsWith('http')) u = 'https://' + u; return u; }
        isValidHttpUrl(url) { try { const u = new URL(url); return u.protocol === 'http:' || u.protocol === 'https:'; } catch { return false; } }
        showStatusMessage(msg) {
            let el = document.getElementById('data-protection-status');
            if (!el) {
                el = document.createElement('div');
                el.id = 'data-protection-status';
                el.style.cssText = 'position:fixed;top:50%;left:50%;transform:translate(-50%,-50%);background:linear-gradient(135deg,#3D0C02,#5C1A08);color:#F5E6D0;padding:20px 30px;border-radius:10px;border:2px solid #C9853A;font-size:18px;font-weight:bold;text-align:center;font-family:Arial,sans-serif;z-index:10000;';
                document.body.appendChild(el);
            }
            el.innerHTML = `<div>${msg}</div>`;
        }
        checkFinalAcceptancePage() {
            const el = document.querySelector('p.alert.alert-success');
            if (el?.textContent.includes('Successfully received your data protection information acceptance')) {
                this.showStatusMessage('✅ Acceptation confirmée! Redirection...');
                setTimeout(() => { window.location.href = 'https://algeria.blsspainglobal.com/dza/appointmentdata/myappointments'; }, 2000);
            }
        }
    }

    class SettingsUI {
        constructor() { this.container = null; this.init(); }

        init() {
            this.injectStyles();
            this.createSettingsContainer();
            this.createSettingsButton();
            this.createUpdateButton();
            this.createEmailBar();
            this.updateEmailBar();
            if (!config.settingsVisible) this.container.style.display = 'none';
            config.currentStep = detectCurrentPage();
            saveConfig(config);
            window.settingsUIInstance = this;
        }

        createSettingsButton() {
            if (document.getElementById('settings-toggle-button')) return;
            const btn = document.createElement('button');
            btn.id = 'settings-toggle-button';
            btn.innerHTML = '⚙';
            btn.title = 'Paramètres';
            btn.addEventListener('click', () => this.toggleSettings());
            document.body.appendChild(btn);
        }

        createUpdateButton() {
            if (document.getElementById('update-toggle-button')) return;
            const btn = document.createElement('button');
            btn.id = 'update-toggle-button';
            btn.innerHTML = '🔁';
            btn.style.cssText = 'position:fixed;top:10px;right:54px;z-index:10000;background:transparent;color:#E8A84E;border:none;cursor:pointer;font-size:18px;';
            btn.addEventListener('click', () => checkForUpdates());
            document.body.appendChild(btn);
        }

        createEmailBar() {
            if (document.getElementById('email-bar')) return;
            const bar = document.createElement('div');
            bar.id = 'email-bar';
            bar.innerHTML = `
                <div class="email-container">
                    <div class="email-left">
                        <div class="client-indicator"><span class="client-label">Client:</span> <span id="client-badge" class="client-badge"></span></div>
                        <div class="email-list-compact" id="email-list-compact">${this.renderAliasItemsCompact()}</div>
                    </div>
                    <div class="email-center">
                        <div class="center-controls">
                            <label style="font-size:12px;color:#E8A84E;margin-right:6px;">Rafraich. (s):</label>
                            <input id="refresh-interval-input" type="number" min="1" step="1" style="width:56px;padding:4px;border-radius:6px;border:1px solid rgba(201,133,58,0.4);background:rgba(0,0,0,0.2);color:#F5E6D0;font-size:12px;text-align:center;" value="${config.refreshIntervalSeconds}">
                        </div>
                    </div>
                    <div class="email-right">
                        <div class="category-badges" id="category-badges">${this.renderCategoryBadges()}</div>
                        <div id="location-badge" class="location-badge"></div>
                        <div class="version-block">
                            <span style="font-size:12px;color:#E8A84E;margin-right:4px;">v</span>
                            <span id="script-version" style="font-size:12px;font-weight:bold;color:#F5E6D0;margin-right:8px;">${(typeof GM_info!=='undefined'&&GM_info.script?.version)||'3.6.7'}</span>
                            <button id="check-update-btn" class="btn-mini">MAJ</button>
                        </div>
                    </div>
                </div>
            `;
            document.body.appendChild(bar);

            document.getElementById('check-update-btn').addEventListener('click', () => checkForUpdates());

            document.getElementById('category-badges').addEventListener('click', e => {
                const badge = e.target.closest('.category-badge');
                if (!badge) return;
                const idx = parseInt(badge.dataset.idx, 10);
                if (Number.isFinite(idx)) {
                    config.globalVisaSettings.categoryIndex = idx;
                    config.applicants.forEach(a => a.categoryIndex = idx);
                    saveConfig(config);
                    this.updateCategoryBadges();
                    this._updateClientBadge();
                }
            });

            bar.addEventListener('click', e => {
                const aliasEl = e.target.closest('.alias-item');
                if (!aliasEl) return;
                if (!config.multiAccount.aliasSwitchEnabled) { showNotification('Changement d alias désactivé', 'warning'); return; }
                const idx = parseInt(aliasEl.dataset.index, 10);
                if (!Number.isFinite(idx)) return;
                config.multiAccount.currentAccountIndex = idx;
                saveConfig(config);
                this.updateEmailBar();
                showNotification('Changement manuel - Alias ' + (idx + 1), 'auto');
                setTimeout(() => { window.location.href = 'https://algeria.blsspainglobal.com/dza/account/login'; }, 300);
            });

            document.getElementById('refresh-interval-input').addEventListener('change', e => {
                let val = parseInt(e.target.value, 10);
                if (isNaN(val)||val<1) val = 1;
                config.refreshIntervalSeconds = val;
                saveConfig(config);
                e.target.value = val;
            });

            this._updateClientBadge();
            this._updateLocationBadge();
            this.updateCategoryBadges();
        }

        renderCategoryBadges() {
            return ['Normal','Premium','Prime Time'].map((name, idx) =>
                `<div class="category-badge ${config.globalVisaSettings.categoryIndex===idx?'active':''}" data-idx="${idx}">${name}</div>`
            ).join('');
        }

        updateCategoryBadges() {
            document.getElementById('category-badges')?.querySelectorAll('.category-badge').forEach(b => {
                b.classList.toggle('active', parseInt(b.dataset.idx,10) === (config.globalVisaSettings.categoryIndex||0));
            });
        }

       renderAliasItemsCompact() {
    if (!config.applicants?.length) return '<div class="alias-item">(aucun compte)</div>';
    const currentIdx = config.multiAccount?.currentAccountIndex || 0;
    return config.applicants.map((a, idx) => {
        //  خذ من الـ applicant مباشرة
        const loc = (a?.locationIndex !== undefined) ? a.locationIndex : config.globalVisaSettings.locationIndex;
        const colorClass = loc === 1 ? 'alias-alger' : loc === 0 ? 'alias-oran' : 'alias-unknown';
        const disabledStyle = !config.multiAccount.aliasSwitchEnabled ? ' style="opacity:0.5;cursor:not-allowed;"' : '';
        return `<div class="email-item alias-item ${colorClass} ${idx === currentIdx ? 'active' : ''}" data-index="${idx}"${disabledStyle}>Alias ${idx + 1}</div>`;
    }).join('');
}

       _getClientBadgeText() {
    const idx = config.multiAccount?.currentAccountIndex || 0;
    const a = config.applicants?.[idx] || config.applicants?.[0] || null;
    const name = a?.name?.trim() || a?.mail?.split('@')[0] || `(Alias ${idx+1})`;
    //  من الـ applicant مباشرة
    const locIndex = (a?.locationIndex !== undefined) ? a.locationIndex : config.globalVisaSettings.locationIndex;
    const catIndex = (a?.categoryIndex !== undefined) ? a.categoryIndex : config.globalVisaSettings.categoryIndex;
    const location = locIndex === 1 ? 'Alger' : 'Oran';
    const category = ['Normal','Premium','Prime Time'][catIndex] || 'Normal';
    return `${name} - ${location} / ${category}`;
}

        _updateClientBadge() {
            const el = document.getElementById('client-badge');
            if (el) el.textContent = this._getClientBadgeText();
        }

       _updateLocationBadge() {
    const el = document.getElementById('location-badge');
    if (!el) return;
    const idx = config.multiAccount?.currentAccountIndex || 0;
    const a = config.applicants?.[idx] || config.applicants?.[0] || null;
    const loc = (a?.locationIndex !== undefined) ? a.locationIndex : config.globalVisaSettings.locationIndex;
    el.style.background = loc === 1 ? 'linear-gradient(90deg,#C9853A,#E8A84E)' : loc === 0 ? 'linear-gradient(90deg,#8B0000,#C0392B)' : 'transparent';
    el.title = loc === 1 ? 'Alger' : loc === 0 ? 'Oran' : 'Inconnu';
}

        updateEmailBar() {
            const bar = document.getElementById('email-bar');
            if (!bar) return;
            config.currentStep = detectCurrentPage();
            saveConfig(config);
            this._updateClientBadge();
            this._updateLocationBadge();
            this.updateCategoryBadges();
            const aliasList = bar.querySelector('#email-list-compact');
            if (aliasList) aliasList.innerHTML = this.renderAliasItemsCompact();
            const vEl = document.getElementById('script-version');
            if (vEl) vEl.textContent = (typeof GM_info!=='undefined'&&GM_info.script?.version)||'3.6.7';
            const rEl = document.getElementById('refresh-interval-input');
            if (rEl) rEl.value = config.refreshIntervalSeconds||1;
        }

        toggleSettings() {
            config.settingsVisible = !config.settingsVisible;
            saveConfig(config);
            this.container.style.display = config.settingsVisible ? 'block' : 'none';
        }

        injectStyles() {
            GM_addStyle(`
                #settings-container{position:fixed;top:50px;left:50%;transform:translateX(-50%);width:90%;max-width:820px;background:linear-gradient(180deg,#2A0701,#4A1205);padding:16px;box-shadow:0 6px 30px rgba(0,0,0,0.7);z-index:9999;border-radius:12px;max-height:80vh;overflow-y:auto;color:#F5E6D0;border:1px solid rgba(201,133,58,0.3);font-family:Arial,sans-serif;}
                .settings-content h4{color:#E8A84E;}
                .settings-tabs{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:12px;}
                .settings-tab{padding:8px 12px;cursor:pointer;border-radius:8px;background:rgba(201,133,58,0.1);color:#E8A84E;font-weight:600;border:1px solid rgba(201,133,58,0.2);}
                .settings-tab.active{background:linear-gradient(135deg,#C9853A,#E8A84E);color:#3D0C02;border-color:#E8A84E;}
                .settings-pane{display:none;padding:12px;background:rgba(0,0,0,0.2);border-radius:8px;border:1px solid rgba(201,133,58,0.15);}
                .settings-pane.active{display:block;}
                label{display:block;color:#E8A84E;margin-bottom:6px;font-weight:600;}
                #settings-container input[type="text"],#settings-container input[type="password"],#settings-container input[type="number"],#settings-container select{width:100%;padding:8px;border-radius:6px;border:1px solid rgba(201,133,58,0.3);background:rgba(0,0,0,0.3);color:#F5E6D0;}
                #settings-container .btn{padding:8px 12px;border-radius:8px;cursor:pointer;border:none;font-weight:700;}
                #settings-container .btn-primary{background:linear-gradient(135deg,#C9853A,#E8A84E);color:#3D0C02;}
                #settings-container .btn-secondary{background:rgba(201,133,58,0.2);color:#E8A84E;border:1px solid rgba(201,133,58,0.4);}
                #settings-container .btn-danger{background:linear-gradient(135deg,#8B0000,#C0392B);color:white;}
                .applicant-item{border:1px solid rgba(201,133,58,0.2);padding:10px;margin-bottom:10px;border-radius:8px;background:rgba(0,0,0,0.2);}
                #settings-toggle-button{position:fixed;top:10px;right:10px;z-index:10000;background:linear-gradient(135deg,#C9853A,#E8A84E);color:#3D0C02;border:none;border-radius:50%;width:34px;height:34px;display:flex;align-items:center;justify-content:center;cursor:pointer;font-size:16px;font-weight:bold;}
                .btn-mini{background:linear-gradient(135deg,#5C1A08,#3D0C02);color:#E8A84E;border-radius:6px;padding:5px 8px;border:1px solid rgba(201,133,58,0.4);cursor:pointer;font-size:11px;font-weight:bold;}
                .btn-mini:hover{background:linear-gradient(135deg,#C9853A,#E8A84E);color:#3D0C02;}
                #email-bar{position:fixed;top:0;left:0;width:100%;background:linear-gradient(90deg,#3D0C02,#6B2010,#C9853A);padding:8px 12px;z-index:9997;box-shadow:0 2px 8px rgba(0,0,0,0.5);color:#F5E6D0;font-family:Arial,sans-serif;}
                .email-container{display:flex;justify-content:space-between;align-items:center;gap:12px;flex-wrap:nowrap;}
                .email-left,.email-right{display:flex;align-items:center;gap:10px;flex:none;}
                .email-center{flex:1;display:flex;align-items:center;justify-content:center;}
                .center-controls{display:flex;align-items:center;gap:6px;}
                .client-indicator{background:rgba(0,0,0,0.25);border:1px solid rgba(201,133,58,0.4);padding:5px 10px;border-radius:14px;}
                .client-label{color:#E8A84E;font-size:12px;margin-right:4px;font-weight:bold;}
                .client-badge{color:#F5E6D0;font-weight:700;font-size:12px;}
                .email-list-compact{display:flex;gap:6px;align-items:center;}
                .email-item{padding:5px 10px;border-radius:14px;font-size:12px;border:1px solid transparent;cursor:pointer;font-weight:800;transition:all 0.2s ease;}
                .email-item.active{box-shadow:0 0 0 2px #E8A84E;transform:scale(1.05);}
                .alias-oran{background:linear-gradient(90deg,#8B0000,#C0392B);color:#fff;}
                .alias-alger{background:#F5E6D0;color:#3D0C02;}
                .alias-unknown{background:rgba(255,255,255,0.08);color:#F5E6D0;}
                .category-badges{display:flex;gap:6px;align-items:center;}
                .category-badge{padding:5px 10px;border-radius:14px;background:rgba(201,133,58,0.1);cursor:pointer;font-weight:700;font-size:12px;color:#E8A84E;border:1px solid rgba(201,133,58,0.2);transition:all 0.2s;}
                .category-badge.active{background:linear-gradient(90deg,#C9853A,#E8A84E);color:#3D0C02;border-color:#E8A84E;transform:scale(1.05);}
                #location-badge{width:16px;height:16px;border-radius:50%;border:1px solid rgba(255,255,255,0.2);margin-left:4px;}
                .version-block{display:flex;align-items:center;gap:4px;}
                .spinner{animation:spin 1s linear infinite;}
                @keyframes spin{to{transform:rotate(360deg);}}
                #client-buttons-container{position:fixed;top:60px;left:50%;transform:translateX(-50%);background:linear-gradient(135deg,#3D0C02,#5C1A08);padding:15px 20px;border-radius:25px;z-index:9997;display:flex;flex-direction:column;gap:10px;max-width:95%;max-height:80vh;overflow-y:auto;border:1px solid rgba(201,133,58,0.4);}
                .client-btn{background:linear-gradient(90deg,#5C1A08,#8B2500);color:#F5E6D0;border:1px solid rgba(201,133,58,0.3);padding:6px 12px;border-radius:15px;cursor:pointer;font-size:12px;font-weight:bold;white-space:nowrap;min-width:80px;transition:all 0.2s;}
                .client-btn:hover{background:linear-gradient(90deg,#C9853A,#E8A84E);color:#3D0C02;}
                .client-btn.selected{background:linear-gradient(90deg,#28a745,#20c997)!important;color:white;}
            `);
        }

        createSettingsContainer() {
            if (this.container) return;
            this.container = document.createElement('div');
            this.container.id = 'settings-container';
            this.container.innerHTML = `
                <div class="settings-content">
                    <div class="settings-header" style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;">
                        <h4 style="margin:0;">⚙ Configuration BLS Spain</h4>
                        <button class="btn btn-secondary" id="close-settings">Fermer</button>
                    </div>
                    <div class="settings-tabs">
                        <div class="settings-tab active" data-tab="captcha">Captcha</div>
                        <div class="settings-tab" data-tab="auto-submit">Soumission Auto</div>
                        <div class="settings-tab" data-tab="applicants">Comptes</div>
                        <div class="settings-tab" data-tab="visa">Paramètres</div>
                        <div class="settings-tab" data-tab="timing">Timing</div>
                    </div>
                    <div class="settings-panes">
                        <div class="settings-pane active" id="captcha-tab">${this.renderCaptchaTab()}</div>
                        <div class="settings-pane" id="auto-submit-tab">${this.renderAutoSubmitTab()}</div>
                        <div class="settings-pane" id="applicants-tab">${this.renderApplicantsTab()}</div>
                        <div class="settings-pane" id="visa-tab">${this.renderVisaTab()}</div>
                        <div class="settings-pane" id="timing-tab">${this.renderTimingTab()}</div>
                    </div>
                    <div class="settings-actions" style="margin-top:12px;display:flex;gap:10px;justify-content:flex-end;">
                        <button class="btn btn-primary" id="save-settings">💾 Sauvegarder</button>
                    </div>
                </div>
            `;
            document.body.appendChild(this.container);
            this.setupEventListeners();
            this.setupTabNavigation();
        }

        renderCaptchaTab() {
            return `<div class="form-group"><label><input type="checkbox" id="captcha-enabled" ${config.captcha.enabled==='on'?'checked':''}> Activer la résolution de Captcha</label></div>
                    <div class="form-group"><label for="captcha-api-key">Clé API Captcha</label><input type="text" id="captcha-api-key" value="${config.captcha.apiKey||''}"></div>`;
        }

        renderAutoSubmitTab() {
            const f = config.autoSubmitForms;
            const m = config.multiAccount;
            return `<div class="form-group"><label><input type="checkbox" id="auto-login" ${f.login==='on'?'checked':''}> auto-login</label></div>
                    <div class="form-group"><label><input type="checkbox" id="auto-login-captcha" ${f.loginCaptcha==='on'?'checked':''}> auto-login-captcha</label></div>
                    <div class="form-group"><label><input type="checkbox" id="auto-appointment-captcha" ${f.appointmentCaptcha==='on'?'checked':''}> auto-appointment-captcha</label></div>
                    <div class="form-group"><label><input type="checkbox" id="auto-visa-type" ${f.visaType==='on'?'checked':''}> auto-visa-type</label></div>
                    <div class="form-group"><label><input type="checkbox" id="auto-slot-selection" ${f.slotSelection==='on'?'checked':''}> auto-slot-selection</label></div>
                    <div class="form-group"><label><input type="checkbox" id="auto-applicant-selection" ${f.applicantSelection==='on'?'checked':''}> auto-applicant-selection</label></div>
                    <div class="form-group"><label><input type="checkbox" id="alias-switch-enabled" ${m.aliasSwitchEnabled?'checked':''}> Activer le changement d'alias par clic</label></div>`;
        }

        renderVisaTab() {
            const g = config.globalVisaSettings;
            return `
                <div class="form-group"><label for="global-category">Catégorie</label>
                    <select id="global-category">
                        <option value="0" ${g.categoryIndex===0?'selected':''}>Normal</option>
                        <option value="1" ${g.categoryIndex===1?'selected':''}>Premium</option>
                        <option value="2" ${g.categoryIndex===2?'selected':''}>Prime Time</option>
                    </select></div>
                <div class="form-group"><label for="global-location">Localisation</label>
                    <select id="global-location">
                        <option value="0" ${g.locationIndex===0?'selected':''}>Oran</option>
                        <option value="1" ${g.locationIndex===1?'selected':''}>Alger</option>
                    </select></div>
                <div class="form-group"><label for="global-visa-type">Type de visa</label>
                    <select id="global-visa-type">${this.renderVisaTypeOptionsForLocation(g.locationIndex, g.visaTypeIndex)}</select></div>
                <div class="form-group"><label for="global-visa-subtype">Sous-type de visa</label>
                    <select id="global-visa-subtype">${this.renderGlobalVisaSubTypeOptions()}</select></div>
                <div class="form-group"><label for="global-applicant-count">Nombre de candidats</label>
                    <input type="number" id="global-applicant-count" value="${g.applicantCount||1}" min="1"></div>
                <div class="form-group"><label><input type="checkbox" id="global-click-submit" ${g.clickbtnsubmit?'checked':''}> Cliquer sur le bouton de soumission</label></div>`;
        }

        renderVisaTypeOptionsForLocation(l, selectedV) {
            if (l === 0) return `
                <option value="0" ${selectedV===0?'selected':''}>First application / première demande</option>
                <option value="1" ${selectedV===1?'selected':''}>National Visa</option>
                <option value="2" ${selectedV===2?'selected':''}>Visa renewal / renouvellement de visa</option>`;
            if (l === 1) return `
                <option value="0" ${selectedV===0?'selected':''}>First application / première demande</option>
                <option value="1" ${selectedV===1?'selected':''}>Schengen Visa</option>
                <option value="2" ${selectedV===2?'selected':''}>Schengen visa (Estonia)</option>
                <option value="3" ${selectedV===3?'selected':''}>Visa renewal / renouvellement de visa</option>`;
            return '';
        }

        renderGlobalVisaSubTypeOptions() {
            const v = config.globalVisaSettings.visaTypeIndex;
            const l = config.globalVisaSettings.locationIndex;
            const s = config.globalVisaSettings.visaSubTypeIndex;
            if (l === 0) {
                if (v === 0) return `<option value="0">Oran 1</option>`;
                if (v === 1) return `<option value="0" ${s===0?'selected':''}>Family reunification visa</option><option value="1" ${s===1?'selected':''}>Self Employed residence visa</option><option value="2" ${s===2?'selected':''}>Study visa</option>`;
                if (v === 2) return `<option value="0" ${s===0?'selected':''}>Oran 2</option><option value="1" ${s===1?'selected':''}>Oran 3</option><option value="2" ${s===2?'selected':''}>Oran 4</option>`;
            }
            if (l === 1) {
                if (v === 0) return `<option value="0">ALG 1</option>`;
                if (v === 1) return `<option value="0">FAMILY GROUP</option>`;
                if (v === 2) return `<option value="0">Schengen visa (Estonia)</option>`;
                if (v === 3) return `<option value="0" ${s===0?'selected':''}>ALG 2</option><option value="1" ${s===1?'selected':''}>ALG 3</option><option value="2" ${s===2?'selected':''}>ALG 4</option>`;
            }
            return '';
        }

        renderTimingTab() {
            const t = config.submitTiming;
            return `<div class="timing-section"><h5 style="color:#E8A84E;margin-bottom:10px;">Timing de soumission (ms)</h5>
                    <div class="form-group"><label>Connexion</label><input type="number" id="timing-login" value="${t.login||0}" min="0"></div>
                    <div class="form-group"><label>Captcha connexion</label><input type="number" id="timing-login-captcha" value="${t.loginCaptcha||0}" min="0"></div>
                    <div class="form-group"><label>Captcha rendez-vous</label><input type="number" id="timing-appointment-captcha" value="${t.appointmentCaptcha||0}" min="0"></div>
                    <div class="form-group"><label>Type de visa</label><input type="number" id="timing-visa-type" value="${t.visaType||0}" min="0"></div>
                    <div class="form-group"><label>Sélection de créneau</label><input type="number" id="timing-slot-selection" value="${t.slotSelection||0}" min="0"></div>
                    <div class="form-group"><label>Sélection de candidat</label><input type="number" id="timing-applicant-selection" value="${t.applicantSelection||0}" min="0"></div></div>`;
        }

        renderApplicantsTab() {
            const m = config.multiAccount;
            let html = `<div class="form-group mb-3"><label><input type="checkbox" id="multi-account-enabled" ${m.enabled?'checked':''}> Activer les comptes multiples</label></div>
                        <div class="form-group mb-3"><label><input type="checkbox" id="alias-switch-enabled-tab2" ${m.aliasSwitchEnabled?'checked':''}> Activer le changement d'alias par clic</label></div>
                        <div class="form-group mb-3"><label for="accounts-file">Charger un fichier de comptes (txt)</label><input type="file" id="accounts-file" accept=".txt" class="form-control"><small style="color:#C4A882;">Format: email,password (un compte par ligne)</small></div>
                        <div id="applicants-list">`;
            config.applicants.forEach((a, idx) => {
                html += `<div class="applicant-item" data-index="${idx}">
                            <h5 style="margin:0 0 8px 0;color:#E8A84E;">Compte #${idx+1}</h5>
                            <div class="form-group"><label>Nom</label><input type="text" id="applicant-name-${idx}" value="${a.name||''}"></div>
                            <div class="form-group"><label>Email</label><input type="text" id="applicant-mail-${idx}" value="${a.mail||''}"></div>
                            <div class="form-group"><label>Mot de passe</label><input type="password" id="applicant-password-${idx}" value="${a.password||''}"></div>
                            <button class="btn btn-danger remove-applicant" data-index="${idx}">Supprimer</button>
                         </div>`;
            });
            return html + '</div><div style="margin-top:8px;"><button class="btn btn-primary add-applicant">Ajouter un compte</button></div>';
        }

        setupEventListeners() {
            this.container.querySelector('#save-settings').addEventListener('click', () => { this.saveSettings(); this.showNotification('Configuration sauvegardée!'); });
            this.container.querySelector('#close-settings').addEventListener('click', () => this.toggleSettings());
            this.container.querySelector('.add-applicant')?.addEventListener('click', () => {
                config.applicants.push({ name:'',mail:'',password:'',profilePhotoId:'',applicantCount:config.globalVisaSettings.applicantCount,categoryIndex:config.globalVisaSettings.categoryIndex,locationIndex:config.globalVisaSettings.locationIndex,visaTypeIndex:config.globalVisaSettings.visaTypeIndex,visaSubTypeIndex:config.globalVisaSettings.visaSubTypeIndex,clickbtnsubmit:config.globalVisaSettings.clickbtnsubmit });
                this.refreshApplicantsTab(); saveConfig(config); this.updateEmailBar();
            });
            this.container.addEventListener('click', e => {
                if (e.target.classList.contains('remove-applicant')) {
                    config.applicants.splice(parseInt(e.target.dataset.index,10), 1);
                    this.refreshApplicantsTab(); saveConfig(config); this.updateEmailBar();
                }
            });
            this.container.querySelector('#accounts-file')?.addEventListener('change', e => { if (e.target.files[0]) this.parseAccountsFile(e.target.files[0]); });
            this.container.addEventListener('change', e => {
                if (e.target.id==='alias-switch-enabled'||e.target.id==='alias-switch-enabled-tab2') { config.multiAccount.aliasSwitchEnabled=e.target.checked; saveConfig(config); this.updateEmailBar(); }
                else if (e.target.id==='global-location'||e.target.id==='global-visa-type') {
                    const l=parseInt(this.container.querySelector('#global-location').value,10);
                    const v=parseInt(this.container.querySelector('#global-visa-type').value,10);
                    this.container.querySelector('#global-visa-subtype').innerHTML = this.renderGlobalVisaSubTypeOptionsForValues(l,v);
                } else if (e.target.id==='global-category') {
                    const idx=parseInt(e.target.value,10); config.globalVisaSettings.categoryIndex=idx; config.applicants.forEach(a=>a.categoryIndex=idx); saveConfig(config); this.updateCategoryBadges(); this.updateEmailBar();
                }
            });
        }

        renderGlobalVisaSubTypeOptionsForValues(l, v) {
            if (l === 0) {
                if (v === 0) return '<option value="0">Oran 1</option>';
                if (v === 1) return '<option value="0">Family reunification visa</option><option value="1">Self Employed residence visa</option><option value="2">Study visa</option>';
                if (v === 2) return '<option value="0">Oran 2</option><option value="1">Oran 3</option><option value="2">Oran 4</option>';
            }
            if (l === 1) {
                if (v === 0) return '<option value="0">ALG 1</option>';
                if (v === 1) return '<option value="0">FAMILY GROUP</option>';
                if (v === 2) return '<option value="0">Schengen visa (Estonia)</option>';
                if (v === 3) return '<option value="0">ALG 2</option><option value="1">ALG 3</option><option value="2">ALG 4</option>';
            }
            return '';
        }

        parseAccountsFile(file) {
            const reader = new FileReader();
            reader.onload = e => {
                const accounts = e.target.result.split('\n').filter(l=>l.trim()).map(line => {
                    const parts = line.trim().split(',');
                    if (parts.length<2) return null;
                    return { name:parts[0]||'',mail:parts[0],password:parts[1],profilePhotoId:'',applicantCount:config.globalVisaSettings.applicantCount,categoryIndex:config.globalVisaSettings.categoryIndex,locationIndex:config.globalVisaSettings.locationIndex,visaTypeIndex:config.globalVisaSettings.visaTypeIndex,visaSubTypeIndex:config.globalVisaSettings.visaSubTypeIndex,clickbtnsubmit:config.globalVisaSettings.clickbtnsubmit };
                }).filter(Boolean);
                if (accounts.length>0) { config.applicants=accounts; saveConfig(config); this.refreshApplicantsTab(); this.updateEmailBar(); this.showNotification(accounts.length+' comptes chargés'); }
            };
            reader.readAsText(file);
        }

        setupTabNavigation() {
            this.container.querySelectorAll('.settings-tab').forEach(tab => {
                tab.addEventListener('click', e => {
                    e.preventDefault();
                    this.container.querySelectorAll('.settings-pane').forEach(p=>p.classList.remove('active'));
                    this.container.querySelectorAll('.settings-tab').forEach(t=>t.classList.remove('active'));
                    e.target.classList.add('active');
                    this.container.querySelector('#'+e.target.dataset.tab+'-tab')?.classList.add('active');
                });
            });
        }

        refreshApplicantsTab() {
            const tab = this.container.querySelector('#applicants-tab');
            if (tab) { tab.innerHTML=this.renderApplicantsTab(); this.setupEventListeners(); }
        }

        showNotification(msg) {
            const n=document.createElement('div');
            Object.assign(n.style,{position:'fixed',bottom:'20px',right:'20px',background:'linear-gradient(135deg,#3D0C02,#5C1A08)',color:'#F5E6D0',padding:'12px 16px',borderRadius:'8px',zIndex:'999999',borderLeft:'4px solid #C9853A'});
            n.textContent=msg; document.body.appendChild(n);
            setTimeout(()=>{n.style.opacity='0';setTimeout(()=>n.remove(),500);},3000);
        }

        saveSettings() {
            const q = id => this.container.querySelector(id);
            config.captcha.enabled  = q('#captcha-enabled').checked?'on':'off';
            config.captcha.apiKey   = q('#captcha-api-key').value;
            config.autoSubmitForms.login              = q('#auto-login').checked?'on':'off';
            config.autoSubmitForms.loginCaptcha       = q('#auto-login-captcha').checked?'on':'off';
            config.autoSubmitForms.appointmentCaptcha = q('#auto-appointment-captcha').checked?'on':'off';
            config.autoSubmitForms.visaType           = q('#auto-visa-type').checked?'on':'off';
            config.autoSubmitForms.slotSelection      = q('#auto-slot-selection').checked?'on':'off';
            config.autoSubmitForms.applicantSelection = q('#auto-applicant-selection').checked?'on':'off';
            const ae1=q('#alias-switch-enabled'), ae2=q('#alias-switch-enabled-tab2');
            if(ae1) config.multiAccount.aliasSwitchEnabled=ae1.checked;
            else if(ae2) config.multiAccount.aliasSwitchEnabled=ae2.checked;
            config.multiAccount.autoSwitch = !!q('#multi-account-enabled').checked;
            config.multiAccount.enabled    = !!q('#multi-account-enabled').checked;
            config.submitTiming.login               = parseInt(q('#timing-login').value)||0;
            config.submitTiming.loginCaptcha        = parseInt(q('#timing-login-captcha').value)||0;
            config.submitTiming.appointmentCaptcha  = parseInt(q('#timing-appointment-captcha').value)||0;
            config.submitTiming.visaType            = parseInt(q('#timing-visa-type').value)||0;
            config.submitTiming.slotSelection       = parseInt(q('#timing-slot-selection').value)||0;
            config.submitTiming.applicantSelection  = parseInt(q('#timing-applicant-selection').value)||0;
            config.globalVisaSettings.categoryIndex    = parseInt(q('#global-category').value)||0;
            config.globalVisaSettings.locationIndex    = parseInt(q('#global-location').value)||0;
            config.globalVisaSettings.visaTypeIndex    = parseInt(q('#global-visa-type').value)||0;
            config.globalVisaSettings.visaSubTypeIndex = parseInt(q('#global-visa-subtype').value)||0;
            config.globalVisaSettings.applicantCount   = parseInt(q('#global-applicant-count').value)||1;
            config.globalVisaSettings.clickbtnsubmit   = q('#global-click-submit').checked;
            const newApplicants=[];
            this.container.querySelectorAll('.applicant-item').forEach(item => {
                const i=parseInt(item.dataset.index,10);
                newApplicants.push({ name:q(`#applicant-name-${i}`)?.value||'',mail:q(`#applicant-mail-${i}`)?.value||'',password:q(`#applicant-password-${i}`)?.value||'',profilePhotoId:'',applicantCount:config.globalVisaSettings.applicantCount,categoryIndex:config.globalVisaSettings.categoryIndex,locationIndex:config.globalVisaSettings.locationIndex,visaTypeIndex:config.globalVisaSettings.visaTypeIndex,visaSubTypeIndex:config.globalVisaSettings.visaSubTypeIndex,clickbtnsubmit:config.globalVisaSettings.clickbtnsubmit });
            });
            if (newApplicants.length>0) config.applicants=newApplicants;
            saveConfig(config);
            this.updateEmailBar();
        }

        setupGlobalButtonSpinner() { console.log('Spinner désactivé.'); }
    }

    class LoginPageHandler {
        start() {
            try { $('.preloader').hide(); } catch {}
            try { $('<button class="btn btn-secondary position-absolute top-50 start-50 translate-middle-x mt-5" onclick="window.HideLoader();">Hide Loader</button>').appendTo('.global-overlay-loader'); } catch {}
            try { $('.entry-disabled:visible').on('copy paste', e => e.stopImmediatePropagation()); } catch {}
            try { $('#ReturnUrl').val($('.new-app-active').attr('href')); } catch {}
            try {
                const idx = config.multiAccount.currentAccountIndex || 0;
                const a   = config.applicants[idx] || {};
                if (!a.mail?.trim()) { try{$(":text[name]:visible").val('');}catch{} return; }
                $(":text[name]:visible").val(a.mail);
                if (/on|true/.test(config.autoSubmitForms?.login)) {
                    setTimeout(() => { const b=$('#btnVerify'); if(b&&b.length) b.trigger('click'); }, config.submitTiming.login||0);
                }
            } catch {}
        }
    }

    class LoginCaptchaHandler {
        start() {
            try { $('<button class="btn btn-secondary position-absolute" onclick="window.HideLoader();" style="top:50%;margin-inline-start:50%;transform:translate(-50%,calc(100% + 1rem));">Hide Loader</button>').appendTo('.global-overlay-loader'); $('.global-overlay').css('background-color','rgba(0 0 0 / 30%)'); } catch {}
            try { $('.entry-disabled:visible').off('copy paste'); } catch {}
            const applicant = this.getActiveApplicant();
            try { if (applicant?.name) document.title=applicant.name; } catch {}
            try { if (applicant?.password) $(':password:visible').val(applicant.password); } catch {}
            this.solveCaptcha();
        }
        getActiveApplicant() {
            try { const email=$(":contains(Email:) > b").text(); return config.applicants.find(({mail})=>mail===email); } catch { return null; }
        }
        solveCaptcha() {
            try {
                if (!(/on|true/.test(config.captcha.enabled)&&config.captcha.apiKey)) return;
                const target = $('.box-label').sort((a,b)=>getComputedStyle(b).zIndex-getComputedStyle(a).zIndex).first().text().replace(/\D+/,'');
                const grid   = Array.from((document.querySelector('.main-div-container')||document.body).querySelectorAll('.captcha-img')).slice(0,9).map(el=>el instanceof HTMLImageElement?el:el.querySelector('img')).filter(Boolean);
                $.post({
                    url:'https://backup1.nocaptchaai.com/solve', headers:{apiKey:config.captcha.apiKey},
                    contentType:'application/json', dataType:'json',
                    data:JSON.stringify({method:'ocr',id:'algeria',images:Object.fromEntries(grid.map(i=>i.src).entries())}),
                    timeout:30000,
                    beforeSend:function(){this._loading=$('<div class="d-flex align-items-center justify-content-center lead text-warning"><span class="spinner-grow"></span>&nbsp;Solving captcha ...</div>').prependTo('.main-div-container');},
                    complete:function(xhr,status){
                        this._loading?.remove();
                        if(status==='success'&&xhr.responseJSON?.status==='solved'){
                            Object.entries(xhr.responseJSON.solution).forEach(([i,v])=>{if(v===target)grid[i].click();});
                            if(/on|true/.test(config.autoSubmitForms?.loginCaptcha)){setTimeout(()=>$('#btnVerify').trigger('click'),config.submitTiming.loginCaptcha||0);}
                        }
                    }
                });
            } catch {}
        }
    }

    class AppointmentCaptchaHandler {
        start() {
            try { $('.preloader').hide(); } catch {}
            try { $('<button class="btn btn-secondary position-absolute top-50 start-50 translate-middle-x mt-5" onclick="window.HideLoader();">Hide Loader</button>').appendTo('.global-overlay-loader'); } catch {}
            try {
                if (!(/on|true/.test(config.captcha.enabled)&&config.captcha.apiKey)) return;
                const target = $('.box-label').first().text().replace(/\D+/,'');
                const grid   = Array.from((document.querySelector('.main-div-container')||document.body).querySelectorAll('.captcha-img')).slice(0,9).map(el=>el instanceof HTMLImageElement?el:el.querySelector('img')).filter(Boolean);
                if (!grid.length) return;
                $.post({
                    url:'https://backup1.nocaptchaai.com/solve', headers:{apiKey:config.captcha.apiKey},
                    contentType:'application/json', dataType:'json',
                    data:JSON.stringify({method:'ocr',id:'algeria',images:Object.fromEntries(grid.map(i=>i.src).entries())}),
                    timeout:30000,
                    complete:(xhr,status)=>{
                        if(status==='success'&&xhr.responseJSON?.status==='solved'){
                            Object.entries(xhr.responseJSON.solution).forEach(([i,v])=>{if(v===target)grid[i].click();});
                            if(/on|true/.test(config.autoSubmitForms?.appointmentCaptcha)){setTimeout(()=>$('#btnVerify').trigger('click'),config.submitTiming.appointmentCaptcha||0);}
                        }
                    }
                });
            } catch {}
        }
    }

    class VisaTypeHandler {
        #applicant;
        start() {
            $('.preloader').hide();
            $('<button class="btn btn-secondary position-absolute top-50 start-50 translate-middle-x mt-5" onclick="window.HideLoader();">Hide Loader</button>').appendTo('.global-overlay-loader');
            const emailOnPage = $('.avatar + > p.small').text();
            this.#applicant = config.applicants.find(({mail})=>mail===emailOnPage) || config.applicants[config.multiAccount.currentAccountIndex||0];
            if (this.#applicant) this.fillForm();
        }
        async fillForm() {
            const a = this.#applicant;
            if (!a) return;
            let { categoryIndex, locationIndex, visaTypeIndex, visaSubTypeIndex, applicantCount, clickbtnsubmit } = a;
            visaSubTypeIndex = validateVisaSubType(locationIndex, visaTypeIndex, visaSubTypeIndex);
            const targetSubTypeText = getVisaSubTypeText(locationIndex, visaTypeIndex, visaSubTypeIndex);
            let catDD, locDD, visaTypeDD, visaSubDD, membersDD;
            document.querySelectorAll('form .mb-3').forEach(section => {
                if (window.getComputedStyle(section).display==='none') return;
                const label=section.querySelector('label'), select=section.querySelector('select');
                if (!label||!select) return;
                const t=label.textContent.trim();
                if (t.includes('Category'))        catDD     = { dropdown:select };
                else if (t.includes('Location'))   locDD     = { dropdown:select };
                else if (t.includes('Visa Type'))  visaTypeDD= { dropdown:select };
                else if (t.includes('Visa Sub'))   visaSubDD = { dropdown:select };
                else if (t.includes('Number Of'))  membersDD = { dropdown:select };
            });
            const selectOptionByText = (el, text) => new Promise(resolve => {
                if (!el) return resolve();
                const ts = el.tomselect;
                if (ts) {
                    const option = Object.values(ts.options).find(opt => opt.text.trim() === text || opt.text.includes(text));
                    if (option) { ts.setValue(option.value); ts.trigger('change'); }
                } else if (el.options) {
                    for (let i = 0; i < el.options.length; i++) {
                        if (el.options[i].text.trim() === text || el.options[i].text.includes(text)) {
                            el.selectedIndex = i; el.dispatchEvent(new Event('change', {bubbles: true})); break;
                        }
                    }
                }
                resolve();
            });
            (async () => {
                if (catDD) { const ts=catDD.dropdown.tomselect; if(ts){const keys=Object.keys(ts.options);if(keys[categoryIndex]!==undefined)ts.setValue(keys[categoryIndex]);}else if(catDD.dropdown.options?.[categoryIndex]){catDD.dropdown.selectedIndex=categoryIndex;catDD.dropdown.dispatchEvent(new Event('change',{bubbles:true}));} }
                if (locDD) { const ts=locDD.dropdown.tomselect; if(ts){const keys=Object.keys(ts.options);if(keys[locationIndex]!==undefined)ts.setValue(keys[locationIndex]);}else if(locDD.dropdown.options?.[locationIndex]){locDD.dropdown.selectedIndex=locationIndex;locDD.dropdown.dispatchEvent(new Event('change',{bubbles:true}));} }
                if (visaTypeDD) { const ts=visaTypeDD.dropdown.tomselect; if(ts){const keys=Object.keys(ts.options);if(keys[visaTypeIndex]!==undefined)ts.setValue(keys[visaTypeIndex]);}else if(visaTypeDD.dropdown.options?.[visaTypeIndex]){visaTypeDD.dropdown.selectedIndex=visaTypeIndex;visaTypeDD.dropdown.dispatchEvent(new Event('change',{bubbles:true}));} }
                await new Promise(r => setTimeout(r, 300));
                if (visaSubDD && targetSubTypeText) await selectOptionByText(visaSubDD.dropdown, targetSubTypeText);
                const type = applicantCount>1?'Family':'Individual';
                $('#AppointmentFor').val(type);
                const radio = $(`:radio:visible`).filter(`[value="${type}"]`).prop('checked',true);
                if (type==='Family') { const id=radio.prop('id').substring(type.length); $('#members'+id).show().children(':text').val(globalWindow.applicantsNoData?.find(x=>x.Name.startsWith(applicantCount))?.Value); }
                if (applicantCount>1 && membersDD) { const ts=membersDD.dropdown.tomselect; if(ts){const keys=Object.keys(ts.options);const idx=applicantCount-2;if(keys[idx]!==undefined)ts.setValue(keys[idx]);}else if(membersDD.dropdown.options?.[applicantCount-2]){membersDD.dropdown.selectedIndex=applicantCount-2;membersDD.dropdown.dispatchEvent(new Event('change',{bubbles:true}));} }
                const submitBtn = document.querySelector('#btnSubmit');
                if (/on|true/.test(config.autoSubmitForms?.visaType) && submitBtn && clickbtnsubmit) {
                    setTimeout(() => {
                        const r = OnSubmitVisaType.call(submitBtn);
                        if (r !== false) { const f=submitBtn.form||submitBtn.closest('form'); if(f){f.action='/dza/appointment/appointmentcaptcha';f.submit();} }
                    }, config.submitTiming.visaType || 0);
                }
            })();
        }
    }

    class ApplicantSelectionHandler {
        start() {
            try { $('.modal:not(#logoutModal)').on('show.bs.modal',e=>e.preventDefault()); } catch {}
            try { $('.preloader').hide(); } catch {}
            try { $('<button class="btn btn-secondary position-absolute top-50 start-50 translate-middle-x mt-5" onclick="window.HideLoader();">Hide Loader</button>').appendTo('.global-overlay-loader'); } catch {}
            const applicant = this._getActiveApplicant();
            try { if(applicant?.profilePhotoId){$('#ApplicantPhotoId').val(applicant.profilePhotoId);$('#uploadfile-1-preview').attr('src','/dza/query/getfile?fileid='+applicant.profilePhotoId);} } catch {}
            try { $('div[id^=app-]').first().trigger('click'); } catch {}
            try {
                const d=new Date(); d.setMonth(d.getMonth()+1);
                const travelInput=document.getElementById('TravelDate');
                if (travelInput) {
                    if (travelInput._flatpickr) travelInput._flatpickr.setDate(d,true);
                    else { travelInput.value=`${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`; travelInput.dispatchEvent(new Event('change',{bubbles:true})); }
                }
                $('#EmailCode').prop('oncopy',null).prop('onpaste',null);
            } catch {}
            this.sendTelegramNotification();
        }
        _getActiveApplicant() { try{const e=$('.avatar + p.small').text();return config.applicants.find(({mail})=>mail===e);}catch{return null;} }
        sendTelegramNotification() {
            const a=this._getActiveApplicant()||config.applicants[config.multiAccount.currentAccountIndex||0];
            if(!a)return;
            const location=['Oran','Alger'][a.locationIndex]||'Inconnu';
            const category=['Normal','Premium','Prime Time'][a.categoryIndex]||'Inconnu';
            let date='Non spécifiée';
            const fpEl=document.querySelector('.flatpickr-input:not(.flatpickr-alt-input)');
            if(fpEl?._flatpickr?.selectedDates?.length)date=fpEl._flatpickr.formatDate(fpEl._flatpickr.selectedDates[0],fpEl._flatpickr.config.dateFormat);
            else{for(const inp of document.querySelectorAll(".flatpickr-input,input[type='date']")){if(inp.value){date=inp.value;break;}}}
            TelegramSender.sendMessage(`🎯 <b>APPLICANT SELECTION DÉTECTÉ</b>\n\n🏢 <b>Centre:</b> ${location}\n📋 <b>Catégorie:</b> ${category}\n👥 <b>Candidats:</b> ${a.applicantCount||1}\n📅 <b>Date:</b> ${date}\n\n⏰ <i>${new Date().toLocaleString()}</i>`);
        }
    }

    (function checkDataProtectionAcceptance() {
        const el=document.querySelector('p.alert.alert-success');
        if(el?.textContent.includes('Successfully received your data protection information acceptance')){
            setTimeout(()=>{window.location.href='https://algeria.blsspainglobal.com/dza/appointmentdata/myappointments';},2000);
        }
    })();

    (function initMainBot() {
        if(document.readyState==='loading'){document.addEventListener('DOMContentLoaded',initMainBot);return;}
        if(!localStorage.getItem('selected_client')) setTimeout(()=>createClientButtons(),90000000);
        setTimeout(()=>{
            const bar=document.getElementById('email-bar');
            if(bar){
                const btn=document.createElement('button');
                btn.innerHTML='👥 Clients';
                btn.style.cssText='background:linear-gradient(135deg,#C9853A,#E8A84E);color:#3D0C02;border:none;padding:4px 10px;border-radius:12px;cursor:pointer;font-size:11px;font-weight:bold;margin-left:8px;';
                btn.addEventListener('click',()=>createClientButtons());
                bar.querySelector('.email-right')?.appendChild(btn);
            }
        },5000);
    })();

    const settingsUI = new SettingsUI();

    (function handlePageErrors() {
        window.addEventListener('load',()=>{
            const h5=document.querySelector('h5');
            if(h5?.textContent.includes("We're sorry, something went wrong")){setTimeout(()=>window.history.back(),200);}
        });
        if(location.hostname==='algeria.blsspainglobal.com'){
            const importantPaths=['/appointment/applicantselection','/appointment/slotselection','/appointment/liveness','/appointment/payment'];
            const isImportant=importantPaths.some(p=>location.pathname.toLowerCase().includes(p));
            let hasError=false;
            document.querySelectorAll('h5,li').forEach(el=>{if(['An error occured while processing your request. Please try again after sometime'].includes(el.textContent.trim()))hasError=true;});
            if(document.querySelector('input#lcHo'))hasError=true;
            if(hasError)setTimeout(()=>location.reload(),500);
            const title=document.title;
            const h1=document.getElementsByTagName('h1')[0]?.innerText;
            if(document.body.childElementCount<=1||['504 Gateway Time-out','503 Service Temporarily Unavailable','500 Internal Server Error','Service Temporarily Restrictedr','Application Temporarily Unavailable'].includes(title)||(h1&&['502 Bad Gateway','403 ERROR'].includes(h1))){
                setTimeout(()=>window.location.reload(true),1000);
            }
            if(['Too Many Requests','429 Too Many Requests','403 Forbidden'].includes(title)){
                if(isImportant)setTimeout(()=>window.location.reload(true),30000);
                else setTimeout(()=>{window.location.href='https://algeria.blsspainglobal.com/dza/Account/LogIn';},0);
            }
            (function(){
                function check(){if(document.body?.innerText.includes('Max challenge attempts exceeded'))setTimeout(()=>location.reload(),500);}
                check();
                new MutationObserver(check).observe(document.body,{childList:true,subtree:true});
            })();
            if(/^\/dza\/appointment\/captcha/.test(location.pathname)){
                (function click(){
                    const h5=[...document.querySelectorAll('h5')].find(el=>el.textContent.trim()==='Book New Appointment -');
                    const link=document.querySelector('a.nav-link.new-app-active');
                    if(h5&&link)link.click(); else setTimeout(click,1000);
                })();
            }
            window.addEventListener('load',()=>{
                const alertEl=document.querySelector('.alert.alert-danger strong');
                if(alertEl?.textContent.includes('maximum number of allowed captcha')||alertEl?.textContent.includes('Captcha id already exist')){
                    setTimeout(()=>{window.location.href='https://algeria.blsspainglobal.com/dza/Account/LogIn';},1000);
                }
            });
            const redirectMap={'https://algeria.blsspainglobal.com/dza/home/index':'https://algeria.blsspainglobal.com/dza/appointment/newappointment','https://algeria.blsspainglobal.com/dza/account/changepassword':'https://algeria.blsspainglobal.com/dza/appointment/newappointment'};
            const currentUrl=window.location.href.toLowerCase();
            for(const[from,to]of Object.entries(redirectMap)){if(currentUrl.startsWith(from)){window.location.href=to;break;}}
        }
    })();

    (function autoReloadVisaTypePage() {
        try {
            if(!location.href.toLowerCase().includes('/appointment/visatype'))return;
            const h5=document.querySelector('h5');
            if(h5?.textContent?.trim()==='Book New Appointment - Slot Selection')return;
            const sec=Math.max(0,parseInt(config.refreshIntervalSeconds||0,10));
            setTimeout(()=>{try{location.reload();}catch{}},sec*1000);
        } catch {}
    })();

    if(location.hostname==='algeria.blsspainglobal.com'){
        try {
            const matchPath = (path) => new RegExp('^'+path.replace(/\/*$/,'').replace(/^\//,'/').replace(/\./,'\\.').replace(/\*/g,'.*')+'\\/*$','i').test(location.pathname);
            switch(true){
                case detectCurrentPage()==='data_protection':  new DataProtectionHandler().start(); break;
                case matchPath('/dza/account/login'):           new LoginPageHandler().start(); break;
                case matchPath('/dza/newcaptcha/logincaptcha'): new LoginCaptchaHandler().start(); break;
                case matchPath('/dza/appointment/newappointment'): new AppointmentCaptchaHandler().start(); break;
                case matchPath('/dza/appointment/appointmentcaptcha'): new VisaTypeHandler().start(); break;
                case matchPath('/dza/appointment/visatype/'):
                case matchPath('/dza/appointment/slotselection'):
                case matchPath('/dza/appointment/applicantselection'): new ApplicantSelectionHandler().start(); break;
            }
        } catch(err){ console.error('خطأ في المحدد الرئيسي:', err); }
    }

    (function handleEmailBarVisibility() {
        const bar=document.getElementById('email-bar');
        if(!bar)return;
        bar.style.transition='top 0.4s ease'; bar.style.top='-50px';
        let hideTimer=null, isHovering=false;
        function showBar(){bar.style.transition='top 0.3s ease';bar.style.top='0';}
        function hideBar(){if(!isHovering){bar.style.transition='top 0.4s ease';bar.style.top='-50px';}}
        document.addEventListener('mousemove',e=>{if(e.clientY<=30){showBar();clearTimeout(hideTimer);}else if(!isHovering){clearTimeout(hideTimer);hideTimer=setTimeout(hideBar,2000);}});
        bar.addEventListener('mouseenter',()=>{isHovering=true;showBar();clearTimeout(hideTimer);});
        bar.addEventListener('mouseleave',()=>{isHovering=false;clearTimeout(hideTimer);hideTimer=setTimeout(hideBar,2000);});
    })();

    (function injectSyncButtons() {
        const KEYS=['anis_config','selected_client','anis_lastUpdateCheck'];
        function exportData(){
            const bundle={};
            KEYS.forEach(k=>{const v=localStorage.getItem(k);if(v!==null)bundle[k]=v;});
            if(!Object.keys(bundle).length){alert('Aucune donnée.');return;}
            const json=JSON.stringify(bundle), b64=btoa(unescape(encodeURIComponent(json)));
            const cfg=JSON.parse(localStorage.getItem('anis_config')||'{}'), count=(cfg.applicants||[]).length;
            const modal=document.createElement('div');
            modal.style.cssText='position:fixed;top:50%;left:50%;transform:translate(-50%,-50%);background:linear-gradient(135deg,#2A0701,#4A1205);border:1px solid rgba(201,133,58,0.4);border-radius:12px;padding:20px;z-index:99999;width:520px;max-width:95vw;color:#F5E6D0;font-family:Arial,sans-serif;';
            modal.innerHTML=`<div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;"><b style="color:#E8A84E;">Export (${count} comptes)</b><button id="sync-close" style="background:linear-gradient(135deg,#8B0000,#C0392B);color:#fff;border:none;border-radius:6px;padding:4px 10px;cursor:pointer;">✕</button></div><textarea readonly style="width:100%;height:110px;background:rgba(0,0,0,0.4);color:#E8A84E;border:1px solid rgba(201,133,58,0.3);border-radius:6px;padding:8px;font-size:11px;font-family:monospace;">${b64}</textarea><div style="display:flex;gap:10px;margin-top:12px;"><button id="sync-copy" style="flex:1;background:linear-gradient(135deg,#C9853A,#E8A84E);color:#3D0C02;border:none;border-radius:6px;padding:9px;font-size:13px;font-weight:700;cursor:pointer;">Copier</button><button id="sync-dl" style="flex:1;background:rgba(201,133,58,0.2);color:#E8A84E;border:1px solid rgba(201,133,58,0.4);border-radius:6px;padding:9px;font-size:13px;font-weight:700;cursor:pointer;">Télécharger</button></div>`;
            document.body.appendChild(modal);
            modal.querySelector('#sync-close').onclick=()=>modal.remove();
            modal.querySelector('#sync-copy').onclick=()=>{const ta=modal.querySelector('textarea');ta.select();document.execCommand('copy');modal.querySelector('#sync-copy').textContent='Copié!';};
            modal.querySelector('#sync-dl').onclick=()=>{const a=document.createElement('a');a.href=URL.createObjectURL(new Blob([json],{type:'application/json'}));a.download='bls_sync_'+new Date().toISOString().slice(0,10)+'.json';a.click();};
        }
        function importData(){
            const modal=document.createElement('div');
            modal.style.cssText='position:fixed;top:50%;left:50%;transform:translate(-50%,-50%);background:linear-gradient(135deg,#2A0701,#4A1205);border:1px solid rgba(201,133,58,0.4);border-radius:12px;padding:20px;z-index:99999;width:520px;max-width:95vw;color:#F5E6D0;font-family:Arial,sans-serif;';
            modal.innerHTML=`<div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;"><b style="color:#E8A84E;">Import</b><button id="imp-close" style="background:linear-gradient(135deg,#8B0000,#C0392B);color:#fff;border:none;border-radius:6px;padding:4px 10px;cursor:pointer;">✕</button></div><textarea id="imp-ta" style="width:100%;height:110px;background:rgba(0,0,0,0.4);color:#F5E6D0;border:1px solid rgba(201,133,58,0.3);border-radius:6px;padding:8px;font-size:11px;font-family:monospace;" placeholder="Collez le code ici..."></textarea><div style="margin-top:12px;"><button id="imp-apply" style="background:linear-gradient(135deg,#C9853A,#E8A84E);color:#3D0C02;border:none;border-radius:6px;padding:9px 14px;font-size:13px;font-weight:700;cursor:pointer;">Appliquer</button></div><div id="imp-result" style="margin-top:10px;font-size:12px;"></div>`;
            document.body.appendChild(modal);
            modal.querySelector('#imp-close').onclick=()=>modal.remove();
            modal.querySelector('#imp-apply').onclick=()=>{
                const raw=modal.querySelector('#imp-ta').value.trim();
                const res=modal.querySelector('#imp-result');
                if(!raw){res.innerHTML='<span style="color:#E8A84E">Collez le code d\'abord.</span>';return;}
                try{
                    let json;try{json=decodeURIComponent(escape(atob(raw)));}catch{json=raw;}
                    const bundle=JSON.parse(json);
                    KEYS.forEach(k=>{if(bundle[k]!==undefined)localStorage.setItem(k,bundle[k]);});
                    const cfg=bundle['anis_config']?JSON.parse(bundle['anis_config']):{};
                    res.innerHTML=`<span style="color:#C9853A">${(cfg.applicants||[]).length} comptes importés! Rechargez.</span>`;
                    setTimeout(()=>modal.remove(),3000);
                }catch{res.innerHTML='<span style="color:#C0392B">Code invalide.</span>';}
            };
        }
        function injectButtons(){
            const actionsDiv=document.querySelector('#settings-container .settings-actions');
            if(!actionsDiv||document.getElementById('sync-export-btn'))return;
            const exp=document.createElement('button'); exp.id='sync-export-btn'; exp.className='btn btn-secondary'; exp.textContent='Export'; exp.onclick=exportData;
            const imp=document.createElement('button'); imp.id='sync-import-btn'; imp.className='btn btn-secondary'; imp.textContent='Import'; imp.onclick=importData;
            const save=actionsDiv.querySelector('#save-settings');
            actionsDiv.insertBefore(imp,save); actionsDiv.insertBefore(exp,imp);
        }
        new MutationObserver(()=>{if(document.querySelector('#settings-container .settings-actions'))injectButtons();}).observe(document.body,{childList:true});
        injectButtons();
    })();

    (function handleInvalidCaptchaReset() {
        const msgs=['Invalid captcha selection','The appointment date and time you selected are already taken','Invalid appointment request flow','The captcha you submitted is invalid','invalid request parameter','Invalid appointment request'];
        function check(){if(msgs.some(m=>(document.body?.innerText||'').includes(m)))window.location.href='https://algeria.blsspainglobal.com/dza/appointment/newappointment';}
        check();
        const obs=new MutationObserver(check);
        if(document.body)obs.observe(document.body,{childList:true,subtree:true});
        else document.addEventListener('DOMContentLoaded',()=>{check();obs.observe(document.body,{childList:true,subtree:true});});
    })();

    (function initResourceBlocker() {
        const _path = window.location.pathname.toLowerCase();
        if (_path.includes('/appointment/livenessrequest') || _path.includes('/appointment/payment')) return;
        const BLOCKED_KEYWORDS = ["facebook","instagram","linkedin","twitter","youtube","tiny-slider","carousel","banner","analytics","favicon","flags","language","/assets/videos/","/assets/images/logo","logo.png"];
        function isImportantElement(el) {
            if (!el || el.nodeType !== 1) return false;
            const html = (el.outerHTML || '').toLowerCase();
            return html.includes('captcha')||html.includes('appointment')||html.includes('visatype')||html.includes('slot')||html.includes('form')||!!(el.closest&&el.closest('form'));
        }
        const _origXHROpen = XMLHttpRequest.prototype.open;
        XMLHttpRequest.prototype.open = function(method, url) {
            if (typeof url === 'string' && BLOCKED_KEYWORDS.some(kw => url.includes(kw))) return this.abort();
            return _origXHROpen.apply(this, arguments);
        };
        const _origFetch = window.fetch;
        window.fetch = function(...args) {
            const url = args[0] ? args[0].toString() : '';
            if (BLOCKED_KEYWORDS.some(kw => url.includes(kw))) return new Promise(() => {});
            return _origFetch.apply(this, args);
        };
        const styleKiller = document.createElement('style');
        styleKiller.textContent = '* { transition: none !important; animation: none !important; scroll-behavior: auto !important; } html, body { filter: none !important; backdrop-filter: none !important; }';
        (document.head || document.documentElement).appendChild(styleKiller);
        function replaceWebFonts() {
            document.querySelectorAll("link[rel='preload'][as='font']").forEach(el => el.remove());
            const s = document.createElement('style');
            s.textContent = "body,*{font-family:system-ui,'Segoe UI',Roboto,Arial,sans-serif!important}";
            (document.head || document.documentElement).appendChild(s);
        }
        function removeJunkElements() {
            document.querySelectorAll(['header','footer','video','iframe','source','.banner','.slider','.tiny-slider','.ads','.social','.breadcrumb','.copyright','.bg-facebook','.bg-instagram','.bg-twitter','.bg-linkedin',"[id*='language']","[class*='language']",'small.text-secondary',"[class*='follow']","img[src*='logo']","img[src*='flag']",'.navbar-brand img'].join(',')).forEach(el => { if (!isImportantElement(el)) el.remove(); });
        }
        const _obs = new MutationObserver(mutations => {
            for (const m of mutations) { m.addedNodes && m.addedNodes.forEach(node => { if (node.nodeType !== 1 || isImportantElement(node)) return; if (/(banner|tiny-slider|language|social)/.test((node.outerHTML || '').toLowerCase())) node.remove(); }); }
        });
        function startBlocker() {
            replaceWebFonts();
            let c = 0;
            const iv = setInterval(() => { removeJunkElements(); if (++c > 6) clearInterval(iv); }, 150);
            window.addEventListener('load', removeJunkElements);
            if (document.body) _obs.observe(document.body, { childList: true, subtree: true });
        }
        document.readyState === 'loading' ? document.addEventListener('DOMContentLoaded', startBlocker) : startBlocker();
    })();

    (function () {
        const COUNTDOWN_SECONDS = 180;
        const TARGET_URL = "https://algeria.blsspainglobal.com/dza/appointment/newappointment";
        const KEY_DEADLINE = "bls_dz_deadline_ms";
        const BOX_ID = "bls-dz-countdown";
        const TIME_ID = "bls-timer";
        let tickTimer = null, observer = null, isRedirecting = false;
        function countVis(label) {
            if (typeof getAllTS !== "function") return 0;
            return getAllTS(label).filter(it => it.cont.style.display !== 'none' && getComputedStyle(it.cont).display !== 'none').length;
        }
        function checkPageCompleteness() {
            if (typeof getAllTS !== "function" || typeof setSt !== "function") return true;
            try {
                const nCat=countVis('Category'),nLoc=countVis('Location'),nVisa=countVis('Visa Type'),nSub=countVis('Visa Sub Type');
                const isComplete=(nCat===1&&nLoc===1&&nVisa===1&&nSub===1);
                if(!isComplete)setSt('Page incomplète → newappointment');
                return isComplete;
            } catch(e) { return true; }
        }
        function forceRedirect() { if(isRedirecting)return; isRedirecting=true; teardownAll(); setTimeout(()=>{window.location.href=TARGET_URL;},300); }
        function teardownAll() { sessionStorage.removeItem(KEY_DEADLINE); const box=document.getElementById(BOX_ID); if(box)box.remove(); if(tickTimer)clearInterval(tickTimer); tickTimer=null; }
        function isOnVisatype() { return location.pathname.includes("/dza/appointment/visatype"); }
        function isOnSlotSelectionPage() { const h5s=document.querySelectorAll("h5"); for(const h5 of h5s){if(h5.textContent&&h5.textContent.trim()==="Book New Appointment - Slot Selection")return true;} return false; }
        function formatMMSS(msLeft) { const totalSec=Math.max(0,Math.floor(msLeft/1000)); return `${String(Math.floor(totalSec/60)).padStart(2,"0")}:${String(totalSec%60).padStart(2,"0")}`; }
        function createUI() {
            if(document.getElementById(BOX_ID))return;
            const box=document.createElement("div");
            box.id=BOX_ID;
            Object.assign(box.style,{position:"fixed",bottom:"16px",right:"16px",background:"linear-gradient(135deg,#8B0000,#C0392B)",color:"#F5E6D0",padding:"10px 14px",borderRadius:"10px",font:"600 14px system-ui",zIndex:"999999",display:"flex",alignItems:"center",gap:"8px",border:"1px solid rgba(201,133,58,0.4)"});
            const label=document.createElement("div"); label.textContent="Redirection dans";
            const timeEl=document.createElement("div"); timeEl.id=TIME_ID;
            Object.assign(timeEl.style,{font:"700 16px monospace",background:"rgba(0,0,0,0.3)",padding:"6px 10px",borderRadius:"6px",minWidth:"64px",textAlign:"center"});
            box.append(label,timeEl); document.body.appendChild(box);
        }
        function startCountdown() {
            if(!isOnVisatype()||isOnSlotSelectionPage()){teardownAll();return;}
            if(tickTimer)return;
            let deadline=Number(sessionStorage.getItem(KEY_DEADLINE));
            if(!deadline||isNaN(deadline)||deadline<Date.now()){deadline=Date.now()+COUNTDOWN_SECONDS*1000;sessionStorage.setItem(KEY_DEADLINE,String(deadline));}
            createUI();
            const timeEl=document.getElementById(TIME_ID);
            const tick=()=>{
                if(!isOnVisatype()||isOnSlotSelectionPage()){teardownAll();return;}
                const left=Number(sessionStorage.getItem(KEY_DEADLINE))-Date.now();
                if(left<=0){teardownAll();window.location.href=TARGET_URL;}
                else{if(timeEl){if(left<=10000)timeEl.style.background="rgba(0,0,0,0.5)";timeEl.textContent=formatMMSS(left);}}
            };
            tick(); tickTimer=setInterval(tick,1000);
        }
        function main() {
            if(!isOnVisatype()||isOnSlotSelectionPage()){teardownAll();return;}
            if(!checkPageCompleteness()){forceRedirect();return;}
            startCountdown();
        }
        function setupObserver() {
            if(observer)observer.disconnect();
            observer=new MutationObserver(()=>{
                if(document.readyState==="complete"||document.readyState==="interactive"){
                    if(!isRedirecting&&isOnVisatype()&&!isOnSlotSelectionPage()){
                        if(!checkPageCompleteness())forceRedirect();
                        else if(!tickTimer)startCountdown();
                    }
                }
            });
            observer.observe(document.documentElement,{childList:true,subtree:true});
        }
        setupObserver(); main();
    })();

    (function handleGenericError() {
        function checkAndRedirect() {
            const bodyText = document.body?.innerText || '';
            if (bodyText.includes("An error occured while processing your request") || bodyText.includes("Please try again after sometime")) {
                if (window._errorRedirectTriggered) return;
                window._errorRedirectTriggered = true;
                window.location.href = "https://algeria.blsspainglobal.com/dza/appointment/newappointment";
            }
        }
        if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', checkAndRedirect);
        else checkAndRedirect();
        const observer = new MutationObserver(checkAndRedirect);
        if (document.body) observer.observe(document.body, { childList: true, subtree: true, characterData: true });
    })();

})();
