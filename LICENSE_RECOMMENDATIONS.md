# Licensing recommendations — not a license grant

This documentation portfolio does not apply a new blanket license or distribute code or binaries. Until a license is explicitly adopted, applicable default copyright rules and GitHub's terms govern; existing third-party rights remain unaffected. Public visibility alone is not an open-source license. Final licensing requires the owner's separate approval and a rights/provenance audit.

- For original documentation the owner has rights to license, consider CC BY 4.0 after approving the scope, attribution and license terms.
- Preserve Linux kernel licensing, generally GPL version 2 only for the kernel as a whole with the documented syscall exception, and individual file SPDX identifiers and compatible licenses. Do not blanket-relicense upstream files.
- Keep kernel-derived patches under applicable upstream terms. Before distributing binaries, determine applicable GPL corresponding-source obligations and supply required materials through a compliant mechanism; do not distribute first and resolve later.
- Review independent scripts separately for original authorship and dependencies before choosing an appropriate software license. Keep third-party notices intact.
- Do not distribute proprietary firmware, vendor blobs, private logs or third-party assets without necessary rights. Do not publish a raw private repository or its full history.
- If publishing documentation, specify precisely which files the license covers and exclude material whose permissions differ. Do not adopt a license until the owner confirms the rights and scope.

Official references: [Linux kernel licensing rules](https://docs.kernel.org/process/license-rules.html); [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); [GitHub licensing guidance](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository). This is a planning recommendation, not legal advice.
