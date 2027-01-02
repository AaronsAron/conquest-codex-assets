# Ultimate v4.0.5 patch verification

A local standalone verification report dated 2027-01-02 UTC recorded a PASS for both supplied patch formats. The source was North America Rev 0 (268435456 bytes, SHA-256 `f14a35cb0b1c86dd1a295f43bbe319a87304aec08d2a3e22bb6a935e9fcca5e6`). The completed target was 268435456 bytes with SHA-256 `b0e8e27e718bcd7aa9f6fb21bd098b15429aad42475fcc58760d6167f242f665`.

- xdelta patch SHA-256: `7c0c397d47e3ceaaff1f7ec78b34babc4a8e8a43c7672049ef50e720bad8f0e1`. Native xdelta 3.1.0 returned exit code 0; its reconstructed output had the target size and SHA-256 and matched the target byte-for-byte.
- BPS patch SHA-256: `3ce36023c8947ea78e80688ca51cd6be923fe4679c7327ed77716781d853fb42`. Floating IPS v198 returned exit code 0; its reconstructed output had the target size and SHA-256 and matched the target byte-for-byte.

The native xdelta tool and the browser creator are in the same implementation family; tool provenance and independence require maintainer review. Browser application of either v4.0.5 patch has not yet been verified. RLMOD installation has not been verified. The local browser allowlist entries are candidates and must not be published until both real browser tests pass.
