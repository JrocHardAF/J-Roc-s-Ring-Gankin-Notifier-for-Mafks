// ==UserScript==
// @name         Jewelry Shop Pulsing Indicator (Mobile Clean Single)
// @namespace    https://github.com/yourname/torn-scripts
// @version      2.2
// @description  Smaller always-visible left-side icon that pulses green when Jewelry Shop is vulnerable, removes old icons
// @match        https://www.torn.com/*
// @grant        none
// ==/UserScript==

(function () {
    const API_KEY = "###PDA-APIKEY###"; // TornPDA injects this
    const SHOP_ID = "jewelry";
    const CHECK_INTERVAL_MS = 30000;
    const LABEL = "Jrocs Ring Ganker";

    // --- HARD CLEANUP: remove any old indicators ---
    document.querySelectorAll("#jrgg-indicator, #jewelry-security-overlay, div[id*='jrgg']").forEach(el => el.remove());

    // Add pulsing animation style
    const style = document.createElement("style");
    style.textContent = `
        @keyframes jrggPulse {
            0%   { box-shadow: 0 0 2px #00ff00, 0 0 4px #00ff00; }
            50%  { box-shadow: 0 0 4px #00ff00, 0 0 8px #00ff00; }
            100% { box-shadow: 0 0 2px #00ff00, 0 0 4px #00ff00; }
        }
        #jrgg-indicator.jrgg-active {
            border: 1px solid #00ff00 !important;
            animation: jrggPulse 1.6s ease-in-out infinite;
        }
    `;
    document.head.appendChild(style);

    // Create indicator
    const indicator = document.createElement("div");
    indicator.id = "jrgg-indicator";
    indicator.textContent = LABEL;
    indicator.title = "Jewelry Shop Security Status";
    Object.assign(indicator.style, {
        position: "fixed",
        left: "6px",
        top: "38%", // slightly higher than before
        transform: "translateY(-50%)",
        zIndex: "2147483647",
        width: "60px",        // 50% smaller width
        height: "16px",       // 50% smaller height
        display: "flex",
        alignItems: "center",
        justifyContent: "center",
        background: "rgba(255, 0, 0, 0.4)", // transparent red
        color: "#fff",
        borderRadius: "4px",
        border: "1px solid #555",
        fontSize: "7px",      // smaller text
        fontWeight: "bold",
        cursor: "pointer",
        transition: "border 0.25s ease, box-shadow 0.25s ease",
        userSelect: "none"
    });

    // Click → go to requested shoplifting page
    indicator.addEventListener("click", () => {
        window.location.href = "https://www.torn.com/page.php?sid=crimes#/shoplifting";
    });

    // Toggle active state
    function setActive(active) {
        if (active) {
            indicator.classList.add("jrgg-active");
            indicator.title = "Guard and Alarm are disabled — ready to shoplift";
        } else {
            indicator.classList.remove("jrgg-active");
            indicator.style.border = "1px solid #555";
            indicator.style.boxShadow = "none";
            indicator.title = "Jewelry Shop Security Status";
        }
    }

    // Check security status
    async function checkSecurity() {
        try {
            const data = await PDA_httpGet(
                `https://api.torn.com/crimes/?selections=shoplifting&key=${API_KEY}`
            );
            const shop = data?.shoplifting?.[SHOP_ID];
            if (!shop) return setActive(false);
            const guardDisabled = shop.security?.guard === false;
            const alarmDisabled = shop.security?.alarm === false;
            setActive(guardDisabled && alarmDisabled);
        } catch {
            setActive(false);
        }
    }

    // Attach once body is ready
    function attachWhenReady() {
        if (document.body) {
            document.body.appendChild(indicator);
            checkSecurity();
            setInterval(checkSecurity, CHECK_INTERVAL_MS);
        } else {
            requestAnimationFrame(attachWhenReady);
        }
    }
    attachWhenReady();
})();
