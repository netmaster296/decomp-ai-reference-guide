# Decompilation, AI, and Game Modding: An Industry Reference Guide for Open-Source Communities

Prepared by Jack Mann Jr.

December 5, 2026

*Research and education reference guide. Not legal advice.*

*Law as of December 5, 2026. U.S. federal, EU and UK sources.*

# Notice: Research and Education, Not Legal Advice

> **Read this first.** I am a law student, not a lawyer, and this guide is not legal advice. It summarizes primary sources (court opinions, statutes, regulations, EU and UK texts, agency reports and court filings) as they stood on December 5, 2026. The law differs from one federal circuit to another and from one country to another, and it changes. Using this guide does not create a lawyer-client relationship with anyone. For general guidance, start with the Electronic Frontier Foundation's Coders' Rights Project, including its Reverse Engineering FAQ (https://www.eff.org/issues/coders/reverse-engineering-faq). EFF says it can help you find "a lawyer qualified to advise on reverse engineering."[^1] If your project receives a takedown notice, a cease-and-desist letter or a lawsuit, or if you are about to make a decision that matters (publishing decompiled code, circumventing DRM, filing a counter-notice), talk to a lawyer licensed where you live first.

# Personal Statement

I am a radical open-source activist and law student. This document is meant to inform the public of the status of the law regarding AI development and use as of December 5, 2026.

We are living in the middle of a storm of economic revolution driven largely by AI and the approach of a post-AI world. Not the least tempestuous of the consequences of the AI revolution is the end of modern cybersecurity. We must act to protect our digital rights immediately. Cybercrime is likely already a massive issue that proceeds largely undetected because sophisticated bad actors may use AI swarms to deattribute—or even reattribute—devastating cyberattacks. Entities like China, Russia, the EU, the United States (NSA, FBI, CIA, Armed Forces), Anthropic, OpenAI, SpaceX, and anyone else with sufficient compute power may, or may soon, possess the capability to freely and unattributably take control of any internet-connected system.

The current security economy is a trust-shifting operation. Organizations trust the vast, decentralized ecosystem of nonprofits, standards bodies, governments, telecoms, cloud/hyperscale companies, and specialized vendors. They must all now modernize their security to prevent the risk of a cyberattack. Even post-quantum and post-AI security methods will eventually fall to sufficiently advanced AI. Frontier models are being deliberately slowed in their release to the public for this very reason. The speed is alarming, and there is a very real and very dangerous cyber arms race occurring.

As a Catholic, I recognize the will of God in every human event in our history. No matter how bleak or unsettling the challenge, it is good; it will set us on a path toward everlasting peace. I call on everyone to recognize the malign design latent within us and reject it. AI, for all the fear around it, is a tool like any other. Its disposition is determined by the user.

I foresee a wonderful world for all of mankind. All resources are abundant. Energy approaches infinity. Labor is fair and fulfilling. We are all just and kind to one another.

Until then, we must follow the law, and the law must provide us with justice. We shall surely see great change in the law shortly. Human events must come to light so that they may be judged. The institutions of man, our law, inherit divine authority from God. Jesus says that he came to this Earth not to make peace but to bring the sword. Our Lady Justice wields the sword of justice until Christ returns to weigh the sins of us all.

Despite all the grandiosity, as individuals, we may only move the world so much. Thus, I ask that we all try to act justly toward one another in pursuit of the wonderful world that may be foreseen. I have prepared this information for my own research but also to share our current state.

Whatever may come in the future, I pray that this document serves you well, reader.

# 1. How to Use This Guide

## 1.1 Who it is for

This guide is written for open-source communities that build total overhauls, engine reimplementations, source ports, tools and mods for video games, most of them licensed under AGPL-3.0. It is rights-forward: it leads with what the law lets you do and the strongest authority for it. Accuracy to the sources comes first, though. Where a case is weaker, narrower or older than its reputation, the guide says so, and where the law is against you, the guide explains how to design around it.

## 1.2 How it is organized

- **Chapter 2 (Quick-Reference Rules)** gives thirteen synthesized rules, each graded for how firm it is.

- **Chapter 3 (Definitions)** defines every term of art used in the guide, with its source and the chapters that use it.

- **Chapters 4 to 11 (Issues I to VIII)** are the topic chapters. Each one states what the leading cases actually held, separates holdings from dicta, and ends with practice points.

- **Chapter 12 (Applications and Scenarios)** applies the doctrines to fourteen concrete modding situations.

- **Chapter 13 (Ethics)** and **Chapter 14 (Practices Checklist)** turn the law into conduct.

- **Chapter 15 (Holdings Table)** lists every decision with its posture, its actual holding, its limits, how the guide uses it, and a confidence grade.

- **Chapter 16 (Table of Authorities)** and **Appendix A (Verification)** document sources, corrections and what remains unverified.

## 1.3 Confidence labels

Every rule and application carries one of four labels:

| **Label**                  | **Meaning**                                                                                                                                      |
|----------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| **Firm**                   | Settled by statute, by the Supreme Court, or by consistent appellate authority with no contrary appellate decision in the sources.               |
| **Binding in one circuit** | Held by a federal court of appeals (or an en banc court) and binding only within that circuit. Elsewhere it is persuasive. The circuit is named. |
| **Argument**               | A reasoned position drawn from holdings, dicta, analogies or district-court rulings. A court could reasonably disagree.                          |
| **Open**                   | No court in the sources has decided the question, or the authorities point in different directions.                                              |

EU and UK statutory rules are labeled **Firm (EU/UK)** where the text is clear and the CJEU has interpreted it, because CJEU interpretations bind the courts of every EU member state.

## 1.4 Holdings, dicta and posture: how to read a case in this guide

A court's **holding** is the narrowest legal proposition necessary to its judgment. Anything else the court says is **dicta** (see Definitions). The **posture** of a case limits what it can hold. Several of the most-cited decompilation cases (*Sega*, *Connectix*, *Atari*, *Lexmark*, *Micro Star*) reviewed preliminary injunctions, so their formal holdings concern a party's *likelihood* of success, even where the court stated its conclusion "as a matter of law." Other cases turned on concessions (*Davidson*), on an assumption (*Google* assumed that the Java API was copyrightable), on a failure of proof (*SAS*, Fed. Cir.), or on a jury-instruction error (*Bateman*). A 4-4 Supreme Court affirmance (*Lotus*) sets no national precedent. A consent judgment (*Yuzu*) or a stipulated dismissal (*re3*) decides nothing at all. Chapter 15 records the posture of every case.

## 1.5 The three-way split used throughout

Every project raises three separate questions:

1. **The act of analysis:** disassembling or decompiling, which makes private, intermediate copies.

2. **What you publish:** your code, tools, databases, patches, documentation, and anything that came from the game.

3. **The circumstances:** whether your copy is lawful, whether it carries DRM, which license terms you accepted, and where you live.

Most bad outcomes come from mixing these up, for example by treating a fair-use ruling about (1) as if it protected everything in (2).

## 1.6 Binding scope in one paragraph

A U.S. court of appeals decision binds only the courts within its circuit. *Sega*, *Connectix*, *Galoob*, *Micro Star*, *MDY*, *Vernor*, *Lenz*, *New Kids* and *Skidmore* bind in the Ninth Circuit (California, Oregon, Washington, Arizona, Nevada, Idaho, Montana, Alaska, Hawaii, Guam and the Northern Mariana Islands). The Federal Circuit decides copyright questions only when a case also involves patent claims, and then it applies (or predicts) the law of the regional circuit, so *Atari*, *Bowers*, *Chamberlain* and *SAS* bind no regional court on copyright. Only Supreme Court decisions (*Google*, *Warhol*, *Cox*, *Sony*, *Grokster*) bind every U.S. court, and only on what they actually decided. District-court decisions (*Bright Tunes*, *NEC*, *Reimerdes*, *Tetris*, *Daybreak*) bind no other court.[^2]

## 1.7 Citation conventions

- Reporter page pins for older cases come from the Caselaw Access Project's star-page markers in the opinion texts. A footnote is cited to the page on which its call appears (e.g., "at 638 n.9").

- Recent decisions not yet paginated in the available texts are pinned to the **slip opinion** ("slip op. at"): *Google*, *Warhol*, *Cox*, *Green*, *SAS* (Fed. Cir.), *Skidmore*, *Thaler* and *Daybreak*. Their reporter volumes and first pages match the Lexis+ headers; reporter pin pages were not checked.

- CJEU judgments are pinned to paragraph numbers (¶).

- Anything that could not be checked against a source text is marked **\[unverified\]** in its footnote and listed in Appendix A.

## 1.8 Running case study: KOTOR and KOTOR II

Two real projects illustrate the spectrum.

- **reone** is an engine reimplementation for *Star Wars: Knights of the Old Republic* and *KOTOR II*. Its README states: "reone adheres to clean-room design principles. We do not condone the use of decompilation - instead, we rely on publicly available information (e.g., file format specification provided by BioWare) and our own observations of the game and its resources." It adds: "We do not distribute copyrighted materials - instead, we require our users and developers to obtain a legal copy of the game." reone is licensed **GPL-3.0, not AGPL-3.0**. The original repository (seedhartha/reone) is archived; development continues at modawan/reone.[^3]

- **The Deadlystream KOTOR 1 GOG Ghidra project**, (Oct. 14, 2025), releases a Ghidra database, labels and a generated header for the GOG swkotor.exe, plus a runtime patcher. It says it is not "BioWare Intellectual Property," not "Kotor's Source Code," and not "A reverse engineering of Kotor 2." KOTOR II support "just needs more work."[^4]

The two projects are unrelated: reone disclaims decompilation, and the Ghidra project covers KOTOR 1 (GOG) only. Both descriptions are the projects' own and were not audited.

# 2. Quick-Reference Rules

These thirteen rules synthesize the patterns across the authorities. Each gives the rule, its confidence label, its basis, and the most important limit. Every rule is stated as doctrine and graded against the opinion texts.

> **These rules are research, not legal advice.** They describe what courts have done. They do not predict what a court will do with your project.

**Rule 1. Studying a lawfully acquired game's code to reach its unprotected functional elements is fair use, if disassembly is necessary and your reason is legitimate.**

*Grade:* **Binding in one circuit (Ninth).** Persuasive elsewhere.

*Basis:* *Sega* states the rule "as a matter of law," and *Connectix* applied it to an emulator. Both arose on appeal from preliminary injunctions.[^5] *Atari* (Fed. Cir., applying Ninth Circuit law) agrees on facts involving purchased chips. *Bateman* (11th Cir.) found *Sega* "persuasive," but only in a footnote offering remand guidance (dicta). *Google v. Oracle* cited both cases approvingly in citation parentheticals, which are descriptions, not holdings.[^6]

*Limit:* Both elements are required. *Sega* itself warns that disassembly is not always the only means of access.[^7]

**Rule 2. Work only from an authorized copy. Copying from an unauthorized copy is not fair use.**

*Grade:* **Argument** (strong, from persuasive appellate authority; no circuit is bound).

*Basis:* *Atari* held that "\[t\]o invoke the fair use exception, an individual must possess an authorized copy of a literary work," on facts where Atari obtained Nintendo's source code from the Copyright Office by misrepresentation.[^8] In *Sega* and *Connectix*, a lawful copy was a *fact* of the case (the parties bought their consoles and cartridges), not a stated element of the rule.

*Limit:* Extending *Atari* to leaked builds is a strong inference. Extending it to say that any EULA breach makes a purchased copy "unauthorized" is an overreading.

**Rule 3. Fair use for the analysis step does not protect what you publish. Publishing a byte-matching decompilation is unadjudicated and is the highest-risk output.**

*Grade:* **Firm** (that analysis rulings do not cover the finished product); **Open** (whether a published matching decomp is fair use).

*Basis:* *Sega*: "Our conclusion does not, of course, insulate Accolade from a claim of copyright infringement with respect to its finished products." *Atari*: "Any copying beyond that necessary to understand the \[10NES\] program was infringement." *Connectix* concerned intermediate copies only.[^9] No court has ruled on the merits of publishing a game decompilation. The closest ruling, *Daybreak* (S.D. Cal. 2025), granted a preliminary injunction against an *EverQuest* server emulator that claimed clean-room reverse engineering, distinguishing *Sega* because the defendants copied expressive assets.[^10]

**Rule 4. Ideas, functions, methods of operation and elements dictated by compatibility are not protected, but U.S. law has no per se rule that interfaces or file formats are free.**

*Grade:* **Firm** (the § 102(b) principle); **Binding in one circuit** (the specific tests: *Altai*, 2d Cir.; *Bateman*, 11th Cir.; *Lotus*, 1st Cir.); **Open** (whether APIs or file formats are copyrightable as such in the U.S.); **Firm (EU/UK)** (functionality, programming languages and data-file formats are not protected program expression: CJEU *SAS*).

*Basis:* 17 U.S.C. § 102(b); *Altai* (abstraction-filtration-comparison); *Bateman* ("It is an incorrect statement of the law that interface specifications are not copyrightable as a matter of law," but compatibility "may negate a finding of infringement"); *Lotus* (menu hierarchy an uncopyrightable method of operation; affirmed 4-4, so not Supreme Court precedent); *Google* (copyrightability only *assumed* "purely for argument's sake"); *SAS* (Fed. Cir.) (plaintiff failed to carry its burden to identify protectable elements).[^11]

*Limit:* *Google* held reimplementing declaring code fair use on a jury record. It did not bless copying implementing code, and a game's art, story and audiovisual expression are "closer to the core" of copyright.

**Rule 5. A clean room is not legally required. It is evidence of independent creation, and its value depends on its records.**

*Grade:* **Firm** (no statute or case requires a clean room); **Argument** (its evidentiary weight).

*Basis:* *Sega* rejected the district court's suggestion that Accolade should have used a clean room, because disassembly was needed to learn the functional specifications. *Altai* never uses the term "clean room." Copying may be inferred from access plus similarity, subconscious copying still infringes (*Bright Tunes*, affirmed on that point in *ABKCO*, 2d Cir.), and in the Ninth Circuit access does not lower the similarity a plaintiff must prove (*Skidmore*, en banc). *NEC v. Intel* treated a litigation clean-room exhibit as evidence that similarities came from constraints; its quotation is only partly verified.[^12]

**Rule 6. In the U.S., the license you accepted is the biggest legal risk. Courts have enforced no-reverse-engineering terms, and whether federal law preempts them is unsettled.**

*Grade:* **Open** nationally; **Binding in one circuit (Eighth)** for *Davidson*'s narrow holding.

*Basis:* *Bowers* (Fed. Cir., predicting First Circuit law; 2-1) held a shrinkwrap no-reverse-engineering clause not preempted. *Davidson* (8th Cir.) enforced Blizzard's terms, but the appellants had conceded fair use and express preemption away, so the court decided only conflict preemption with § 1201(f). *ProCD* (7th Cir.) enforced a shrinkwrap license and held two-party contracts generally not equivalent to copyright, while refusing a per se rule. *Vault* (5th Cir.) held preempted a Louisiana *statute* authorizing anti-decompilation terms.[^13]

*Limit:* Contracts bind only their parties. In the Ninth Circuit, breaching a license *covenant* is a contract claim, not infringement, unless the term is a *condition* tied to an exclusive right (*MDY*).[^14]

**Rule 7. DMCA § 1201 is a separate wall: circumventing an access control (or trafficking in a circumvention tool) can be unlawful even if your use is fair.**

*Grade:* **Firm** (§ 1201 is a distinct violation); **Binding in one circuit** (fair use is no defense: Second Circuit, *Corley*); **Open** in the Ninth Circuit (*MDY* n.12 left fair use as a § 1201 defense open); circuit split on an infringement nexus (*MDY*, 9th Cir., none required; *Chamberlain*, Fed. Cir., required; no other circuit has adopted *Chamberlain*).

*Basis:* 17 U.S.C. § 1201(a)(1)(A), (a)(2), (b)(1), (c)(1); *Corley*, 273 F.3d at 443; *Green* (D.C. Cir.) (describing the statute in rejecting facial First Amendment challenges); *MDY*, 629 F.3d at 950 & n.12, 952; *Chamberlain*, 381 F.3d at 1202.[^15]

*Note:* *Green* is a First Amendment case; its statement that fair use is no defense describes the statute. The Second Circuit's *Corley* is the better authority, and the Ninth Circuit has expressly left the question open.

**Rule 8. The § 1201(f) interoperability exemption and the triennial exemptions are narrow. DRM-free copies avoid most § 1201 questions.**

*Grade:* **Firm** (statutory text); **Binding in one circuit** for specific readings (*Davidson*, 8th Cir.); **Argument** for *Reimerdes*'s readings (district court).

*Basis:* § 1201(f)(1)-(4); *Davidson* (no § 1201(f) where unauthorized copies played on the emulator); *Reimerdes* ((f)(3) does not cover "public dissemination of means of circumvention"); *Lexmark* (6th Cir.) (§ 1201(f) potentially available, "at least in the preliminary injunction context"); *MDY* and *Chamberlain* did not reach (f). The 2024 video-game exemptions cover only abandoned authentication servers and preservation by eligible institutions.[^16]

**Rule 9. Shipping or retelling a game's creative expression infringes even if no code is copied. New stories set in the game's world, with its characters, are likely derivative "sequels." Runtime-only changes that incorporate no expression are not derivative works.**

*Grade:* **Binding in one circuit (Ninth)** (*Micro Star*; *Galoob*); **Argument** elsewhere (*Tetris* is a district court).

*Basis:* *Micro Star* (user-made levels sold on CD were "sequels" telling "new ... tales of Duke's fabulous adventures"; preliminary-injunction posture); *Galoob* (the Game Genie did not "incorporate a protected work in some concrete or permanent form"; Judge Rymer concurred only in the judgment, and *Micro Star* later called *Galoob*'s fair-use discussion "clearly dicta"); *Tetris* (D.N.J.) (copying the look of a game infringed with no code copied).[^17]

*Note:* New quests, characters and art are your own expression only if they do not tell the original game's story.

**Rule 10. A general-purpose tool's maker is not contributorily liable merely because it knows some users will infringe. Inducement, or a product tailored to infringement, still creates liability.**

*Grade:* **Firm** for services (Supreme Court, *Cox*); **Argument** as applied to software tools and engines (strong analogy); **Open** for vicarious liability, which *Cox* did not decide.

*Basis:* *Cox* (contributory liability requires inducement or a service "tailored to that infringement"; "mere knowledge" is insufficient); *Sony* (staple-article rule); *Grokster* (inducement).[^18]

*Limit:* *Cox* does not address direct infringement, § 1201 trafficking, or contract. Two Justices concurred only in the judgment.

**Rule 11. Takedowns, not judgments, are how publishers enforce. Senders must consider fair use; counter-notices are a right, but they carry real costs.**

*Grade:* **Firm** (§ 512 text); **Binding in one circuit (Ninth)** (*Lenz*: consider fair use; subjective good-faith standard).

*Basis:* 17 U.S.C. § 512(c), (f), (g); *Lenz*. *Papenhoff* (re3) ended in a stipulated dismissal, *Yuzu* in a consent judgment, and neither produced a ruling.[^19]

**Rule 12. In the EU and UK, lawful users hold statutory rights to observe, study and test a program, and to decompile it for interoperability, that no contract can remove. Those rights stop at "substantially similar" expression.**

*Grade:* **Firm (EU/UK).**

*Basis:* Directive 2009/24/EC arts. 5(3), 6, 8; CDPA 1988 ss. 50B, 50BA, 296A; CJEU *SAS* (C-406/10); *Top System* (C-13/20) (decompiling to correct errors, only as necessary); *Datel* (C-159/23) (runtime variable data not protected program expression).[^20]

*Limit:* Article 6 requires indispensability for interoperability with an *independently created* program and bars using the information for a program "substantially similar in its expression."

**Rule 13. A machine cannot be an author under the U.S. Copyright Act. Human-directed, AI-assisted work can be protected, but how much human contribution suffices, and whether an AI that saw decompiled code can be a clean-room implementer, are open.**

*Grade:* **Binding in one circuit (D.C.)** (machine authorship; certiorari denied); **Open** (AI-assisted line-drawing; AI clean rooms).

*Basis:* *Thaler* held only that the Creativity Machine could not be the author, and it said the human-authorship rule "does not prohibit copyrighting work that was made by or with the assistance of artificial intelligence." The phrase "purely AI-generated material" is the Copyright Office's, not the court's.[^21]

*Note:* The rule that "purely AI output has no copyright" does not come from *Thaler*. The holding is narrower.

# 3. Definitions

Terms are listed alphabetically. Each entry gives a plain-English definition, its source (statute, case with pin, or other text), and the sections of this guide that use it. "Ch." means chapter; "§" means a numbered section of this guide unless a statute is named. Sources for statutes are 17 U.S.C. unless stated otherwise.

**Abstraction-filtration-comparison (AFC).** The Second Circuit's three-step test for whether one program copies another's non-literal structure: (1) break the program into levels of abstraction, (2) filter out unprotected material such as ideas, elements dictated by efficiency or external factors (including "compatibility requirements of other programs with which a program is designed to operate in conjunction"), and public-domain material, and (3) compare what remains. *Source:* *Altai*, 982 F.2d at 706-11 (quoting Nimmer at 709-10). *Used in:* §§ 5.1, 5.4, 12.2-12.4.

**Access (as proof of copying).** A defendant's opportunity to see or hear the plaintiff's work. Copying "may be inferred where a plaintiff establishes that the defendant had access to the copyrighted work and that the two works are substantially similar." *Source:* *ABKCO*, 722 F.2d at 997 (quoting *Warner Bros.*). *Used in:* §§ 5.2, 11.3, 12.3-12.4.

**Access control / copy control.** An access control is a technological measure that "effectively controls access to a work" (§ 1201(a)); a copy control (sometimes "rights control") "effectively protects a right of a copyright owner" such as the right to copy (§ 1201(b)). Circumventing an access control is banned; circumventing a copy control is not, but trafficking in tools for either is. *Source:* § 1201(a)(1)(A), (a)(2), (b)(1); *MDY*, 629 F.3d at 942-45. *Used in:* Ch. 7; § 12.8.

**AGPL-3.0 (GNU Affero General Public License v3).** A copyleft license. Like the GPL, it requires that distributed modified versions carry their source code under the same license; section 13 adds that a modified version offered to users "remotely through a computer network" must offer them its source. It works only through the licensor's copyright, so it cannot license the publisher's material and has nothing to attach to in material that has no human author. *Source:* GNU AGPL v3, § 13; *Thaler*, slip op. at 3. *Used in:* §§ 11.2, 12.12; Ch. 14.

**Anti-circumvention.** The rule that "\[n\]o person shall circumvent a technological measure that effectively controls access to a work protected under this title." It is a separate violation from copyright infringement. *Source:* § 1201(a)(1)(A); *MDY*, 629 F.3d at 943-45. *Used in:* Ch. 7; §§ 12.8, 12.14.

**Anti-trafficking.** The rules against making or offering a technology "primarily designed or produced" to circumvent an access control (§ 1201(a)(2)) or a copy control (§ 1201(b)(1)). Exemptions issued in rulemaking never cover trafficking. *Source:* § 1201(a)(1)(E), (a)(2), (b)(1). *Used in:* Ch. 7; §§ 9.2, 12.8, 12.14.

**Audiovisual work.** A work that consists of "a series of related images which are intrinsically intended to be shown by the use of machines," with any accompanying sounds. A game's screens, characters and sequences are protected as audiovisual expression separately from its code. *Source:* § 101; *Lexmark*, 387 F.3d at 548 (game code operates on "two planes"); *MDY*, 629 F.3d at 942-43 ("dynamic non-literal elements"). *Used in:* §§ 7.3, 8.2-8.3, 12.6.

**Binding vs. persuasive authority.** A decision binds the courts below it in the same system (a court of appeals binds the district courts in its circuit; the Supreme Court binds all). Every other decision is persuasive: a court may follow it, but need not. *Source:* general; see § 1.6 and *Bowers*, 320 F.3d at 1322-23 (Federal Circuit applies regional-circuit law). *Used in:* § 1.6; Chs. 2, 15.

**Byte-matching (matching) decompilation.** A reconstruction of source code that, when compiled with the original toolchain, produces a binary identical to the original byte for byte. It is designed to reproduce the original's structure, so it is the output most exposed to a reproduction or derivative-work claim. *Source:* technical term; Godfrey, 12 Hastings Sci. & Tech. L.J. at 6 (a decompiled translation is "unambiguously, a derivative work"). *Used in:* Ch. 2 (Rule 3); §§ 5.4, 10.4, 12.5.

**Clean room / Chinese wall.** A development process that separates the people who study the original program (and write functional specifications) from the people who write the new code (and see only the specifications). "Chinese wall" is an older term for the same separation. *Sega* defines it: "A 'clean room' is a procedure used in the computer industry in order to prevent direct copying of a competitor's code during the development of a competing product. Programmers in clean rooms are provided only with the functional specifications for the desired program." No statute or case requires one. *Source:* *Sega*, 977 F.2d at 1526. *Used in:* Ch. 2 (Rule 5); §§ 5.2, 11.3, 12.3-12.4, 12.6; Ch. 13.

**Consent judgment.** A judgment whose terms the parties agreed to and asked the court to enter. It binds the parties (and those acting in concert with them), but it decides no contested legal question and has no precedential value. *Source:* Final Judgment and Permanent Injunction, *Tropic Haze*, ECF No. 11 (Mar. 6, 2024). *Used in:* § 9.2; Ch. 15.

**Contributory infringement.** Liability for another person's infringement. After *Cox*, a service provider is contributorily liable "only if it intended that the provided service be used for infringement," shown by inducement or by a service "tailored to that infringement." *Source:* *Cox*, slip op. at 7; *Grokster*, 545 U.S. at 930. *Used in:* §§ 8.4, 12.6.

**Copyleft.** A licensing approach that uses copyright to require that copies and modified versions stay under the same free license. GPL-3.0 and AGPL-3.0 are copyleft licenses. *Source:* GNU AGPL v3 (preamble). *Used in:* § 11.2; § 12.12.

**Counter-notice.** A sworn statement under § 512(g) by the person whose material was taken down that it was removed "as a result of mistake or misidentification." It requires the person's name, address and phone number and consent to federal jurisdiction. The host restores the material in "not less than 10, nor more than 14, business days" unless the claimant sues. *Source:* § 512(g)(2)(C), (g)(3). *Used in:* § 9.6; § 12.11.

**Covenant vs. condition.** A *covenant* is a contractual promise; breaking it is breach of contract. A *condition* limits the scope of the license itself; acting outside it can be infringement. In the Ninth Circuit, breach of a license term is infringement only if the term is a condition and there is "a nexus between the condition and the licensor's exclusive rights of copyright." *Source:* *MDY*, 629 F.3d at 939-41. *Used in:* §§ 6.2, 12.9.

**DCO (Developer Certificate of Origin).** A short statement, made by a "Signed-off-by" line on each commit, that the contributor wrote the contribution or otherwise has the right to submit it under the project's license. *Source:* Developer Certificate of Origin, Version 1.1. *Used in:* § 11.2; Ch. 14.

**Decompilation vs. disassembly.** *Disassembly* turns machine code into assembly language. *Decompilation* goes further, to higher-level pseudo-source. UK law describes decompiling as converting a program "expressed in a low level language" into "a higher level language." Courts often use the terms loosely; *Sega*'s rule speaks of "disassembly." *Source:* CDPA s. 50B(1); *Bateman*, 79 F.3d at 1539 n.18 (quoting Nimmer); *Connectix*, 203 F.3d at 599-600 ("static" and "dynamic" examination). *Used in:* Ch. 4; §§ 10.1-10.3, 12.1-12.2.

**Derivative work.** "\[A\] work based upon one or more preexisting works," in which a work is "recast, transformed, or adapted." Preparing one is an exclusive right of the copyright owner. In the Ninth Circuit, a derivative work "must incorporate a protected work in some concrete or permanent form." *Source:* §§ 101, 106(2); *Galoob*, 964 F.2d at 967-68; *Micro Star*, 154 F.3d at 1110-12. *Used in:* Ch. 8; §§ 12.5-12.7.

**Dicta vs. holding.** The *holding* is the narrowest legal proposition necessary to the court's judgment, read in light of the posture. *Dicta* are statements not necessary to the result; they can persuade but do not bind. Example: the Ninth Circuit said that "the fair use analysis in Galoob was not necessary and therefore is clearly dicta." *Source:* *Micro Star*, 154 F.3d at 1113. *Used in:* § 1.4; Chs. 2, 15.

**Dynamic non-literal elements.** The Ninth Circuit's term for the real-time experience of an online game (what players see and hear as the game runs with the server), as distinct from the literal code and the individual art assets on disk. *Source:* *MDY*, 629 F.3d at 942-43, 952-54. *Used in:* §§ 5.5, 7.3, 7.6, 12.14.

**En banc.** A rehearing by all the active judges of a court of appeals (or a large panel in the Ninth Circuit), which can overrule the circuit's own earlier panel decisions. *Source:* *Skidmore*, slip op. at 7 (en banc court "overrule\[s\] our precedent to the contrary" on the inverse-ratio rule). *Used in:* § 5.2.

**Equally divided affirmance.** When the Supreme Court splits 4-4, the lower-court judgment is affirmed without opinion. The affirmance has no precedential weight; the lower-court decision binds only in its own circuit. *Source:* *Lotus*, 516 U.S. 233 (1996) ("affirmed by an equally divided Court"; Justice Stevens took no part). *Used in:* §§ 1.4, 5.1; Ch. 15.

**Error correction (EU Art. 5(1)).** The right of a lawful acquirer to reproduce and adapt a program, without authorization, where "necessary for the use of the computer program by the lawful acquirer in accordance with its intended purpose, including for error correction." The CJEU held that this permits decompiling "to correct errors affecting its operation," only "to the extent necessary." *Source:* Directive 2009/24/EC, art. 5(1); *Top System*, ¶¶ 53, 74. *Used in:* §§ 10.2, 12.10, 12.13.

**Essential step (§ 117).** The owner of a copy of a program may make a copy or adaptation that is "an essential step in the utilization of the computer program in conjunction with a machine" and used "in no other manner." *Source:* § 117(a)(1); *Vault*, 847 F.2d at 260-61. *Used in:* §§ 4.6, 6.2.

**Fair use; the four factors.** A defense to infringement for uses such as criticism, comment, teaching, "scholarship, or research." Courts weigh "(1) the purpose and character of the use ...; (2) the nature of the copyrighted work; (3) the amount and substantiality of the portion used in relation to the copyrighted work as a whole; and (4) the effect of the use upon the potential market for or value of the copyrighted work." Fair use is a mixed question of law and fact; the ultimate question is one of law. *Source:* § 107; *Google*, slip op. at 19-20. *Used in:* Chs. 4-5; §§ 12.1-12.6.

**First sale.** The owner of a lawfully made copy may sell or otherwise dispose of that copy without the copyright owner's permission. It applies to owners, not licensees. *Source:* § 109(a); *Vernor*, 621 F.3d at 1110-11. *Used in:* § 4.6.

**Holding.** See *Dicta vs. holding*.

**Human authorship.** The requirement that a copyrightable work be "authored in the first instance by a human being." It does not bar protection for work "made by or with the assistance of artificial intelligence" where a human is the author. *Source:* *Thaler*, slip op. at 3, 18. *Used in:* Ch. 11; §§ 12.4, 12.12.

**Idea/expression dichotomy.** Copyright protects the way an idea is expressed, never the idea itself: "In no case does copyright protection for an original work of authorship extend to any idea, procedure, process, system, method of operation, concept, principle, or discovery." *Source:* § 102(b); *Altai*, 982 F.2d at 703-06. *Used in:* Chs. 4-5, 12.

**Independent creation.** Creating a similar work without copying is not infringement, because copyright (unlike a patent) protects only against copying: "independent reproduction of a copyrighted ... work is not infringement." *Source:* *ABKCO*, 722 F.2d at 998 (quoting *Alfred Bell*). *Used in:* §§ 5.2, 11.3, 12.3-12.4.

**Inducement.** Liability of "one who distributes a device with the object of promoting its use to infringe copyright, as shown by clear expression or other affirmative steps taken to foster infringement." *Source:* *Grokster*, 545 U.S. at 936-37. *Used in:* § 8.4; § 12.6.

**Intermediate copying.** Copies made along the way to a final product (for example, copies of a program made while disassembling it) that do not appear in the product. They can infringe "regardless of whether the end product of the copying also infringes," but may be fair use. *Source:* *Sega*, 977 F.2d at 1518-19; *Connectix*, 203 F.3d at 602-08. *Used in:* Ch. 4; §§ 12.1-12.2.

**Interoperability.** In § 1201(f), "the ability of computer programs to exchange information, and of such programs mutually to use the information which has been exchanged." In EU Article 6, decompilation must be "indispensable to obtain the information necessary to achieve the interoperability of an independently created computer program with other programs." *Source:* § 1201(f)(4); Directive 2009/24/EC, art. 6(1). *Used in:* §§ 7.4, 10.1-10.4, 12.10.

**Inverse-ratio rule.** A rejected rule that a plaintiff who shows a high degree of access needs to show less similarity. The Ninth Circuit abrogated it: "access, however, in no way can prove substantial similarity." *Source:* *Skidmore*, slip op. at 32. *Used in:* § 5.2.

**Lawful acquirer / lawful user.** The person entitled to the EU and UK software exceptions: a "lawful acquirer" (Art. 5(1)), a "person having a right to use" the program (Art. 5(2)-(3)), a "licensee or ... another person having a right to use a copy" (Art. 6(1)(a)), or a "lawful user" (CDPA ss. 50A-50C). *Source:* Directive 2009/24/EC, arts. 5-6; CDPA ss. 50A-50C, 296A; *Top System*, ¶ 53 ("lawful purchaser"). *Used in:* Ch. 10; § 12.10.

**Licensee vs. owner.** In the Ninth Circuit, a software user is a licensee, not an owner, of a copy where the copyright owner "(1) specifies that the user is granted a license; (2) significantly restricts the user's ability to transfer the software; and (3) imposes notable use restrictions." Licensees cannot invoke first sale or § 117. *Source:* *Vernor*, 621 F.3d at 1110-11. *Used in:* § 4.6.

**Literal vs. non-literal elements.** *Literal* elements are the code itself (source or object). *Non-literal* elements are structure, sequence, organization, user interface and audiovisual output. *Source:* *Altai*, 982 F.2d at 696, 701-02; *Bateman*, 79 F.3d at 1544-45. *Used in:* §§ 5.1, 7.3.

**Merger.** When an idea can be expressed in only one or a few ways, the expression "merges" with the idea and is not protected. "To the extent compatibility requires that a particular code sequence be included in the component device to permit its use, the merger and scenes á faire doctrines generally preclude the code sequence from obtaining copyright protection." *Source:* *Lexmark*, 387 F.3d at 536; *Atari*, 975 F.2d at 840 (no merger "so long as alternate expressions are available"). *Used in:* §§ 5.1, 12.2.

**Method of operation (§ 102(b)).** A means by which a person operates something. The First Circuit held a menu command hierarchy "an uncopyrightable 'method of operation'" (affirmed 4-4, so not national precedent). *Source:* § 102(b); *Lotus*, 49 F.3d at 815. *Used in:* § 5.1.

**Nexus (infringement nexus under § 1201).** The question whether a § 1201 plaintiff must show that the circumvention bears "a reasonable relationship to the protections that the Copyright Act otherwise affords." The Federal Circuit requires it; the Ninth Circuit does not. *Source:* *Chamberlain*, 381 F.3d at 1202; *MDY*, 629 F.3d at 948-52. *Used in:* § 7.2.

**Nominative fair use.** Trademark doctrine allowing use of another's mark to refer to that party's product, if (1) the product is not readily identifiable without the mark, (2) only so much of the mark as is reasonably necessary is used, and (3) nothing suggests sponsorship or endorsement. *Source:* *New Kids*, 971 F.2d at 308 & n.7. *Used in:* § 8.5; Ch. 14.

**Notice and takedown (§ 512).** The safe-harbor process under which a host that receives a notice meeting § 512(c)(3) expeditiously removes the identified material. *Source:* § 512(c)(1)(C), (c)(3). *Used in:* Ch. 9; § 12.11.

**Observe, study or test (EU Art. 5(3); CDPA s. 50BA).** The right of a person entitled to use a program to "observe, study or test the functioning of the program in order to determine the ideas and principles which underlie any element of the program" while performing acts of loading, displaying, running, transmitting or storing it. Contrary contract terms are void. *Source:* Directive 2009/24/EC, arts. 5(3), 8; CDPA ss. 50BA, 296A; CJEU *SAS*, ¶¶ 50-62. *Used in:* Ch. 10.

**Preemption (§ 301); extra element.** Federal law displaces state-law rights "equivalent to any of the exclusive rights within the general scope of copyright." A state claim survives if it requires an "extra element" that makes it qualitatively different, such as a contractual promise or a breach of confidence. Conflict (or "obstacle") preemption is a separate doctrine: a state law that conflicts with federal rights, such as § 117, is void. *Source:* § 301(a), (b)(3); *Altai*, 982 F.2d at 716-17; *ProCD*, 86 F.3d at 1454-55; *Vault*, 847 F.2d at 269-70. *Used in:* Ch. 6.

**Preliminary injunction (PI).** An order issued early in a case to preserve the status quo. The movant must show a likelihood of success on the merits, likely irreparable harm, a favorable balance of equities, and that the injunction serves the public interest. An appellate ruling on a PI decides only likelihood of success unless the court says more. *Source:* *Daybreak*, slip op. at 3 (citing *Winter v. NRDC*, 555 U.S. 7, 20 (2008)). *Used in:* §§ 1.4, 5.5; Ch. 15.

**Recompilation.** Compiling decompiled or reconstructed source code back into an executable. Recompiling a matching decompilation reproduces the original binary; recompiling a modified one produces a port or patched build. *Source:* technical term; Take-Two notice (Dec. 1, 2026) (alleging that third parties work "to decompile, translate, and recompile these leaked console binaries"). *Used in:* §§ 9.4, 12.5.

**Scènes à faire.** Elements that follow naturally from a setting, genre or external constraint (standard features, conventions, compatibility requirements) and so are not protected. In software, the doctrine filters out elements "dictated by external constraints." *Source:* *Altai*, 982 F.2d at 706, 709-10; *Lexmark*, 387 F.3d at 535-36. *Used in:* §§ 5.1-5.2, 12.2.

**Statutory damages.** Damages fixed by statute without proof of actual loss: \$750 to \$30,000 per work infringed, up to \$150,000 for willful infringement. Available for infringement, not for breach of contract. *Source:* § 504(c); Compl. ¶ 40, *Papenhoff*, ECF No. 1. *Used in:* §§ 6.2, 9.1.

**Subconscious copying.** Copying that the defendant did not know he was doing. It still infringes: "no less so even though subconsciously accomplished." *Source:* *Bright Tunes*, 420 F. Supp. at 180-81, *aff'd on this point*, *ABKCO*, 722 F.2d at 997-99. *Used in:* § 5.2; §§ 12.3-12.4.

**Substantial non-infringing use (staple article).** The sale of copying equipment "does not constitute contributory infringement if the product is widely used for legitimate, unobjectionable purposes. Indeed, it need merely be capable of substantial noninfringing uses." *Source:* *Sony*, 464 U.S. at 442; *Cox*, slip op. at 7-8. *Used in:* § 8.4; § 12.6.

**Substantial similarity.** The degree of resemblance in protected expression needed to show unlawful copying, judged after unprotected elements are filtered out. *Source:* *Altai*, 982 F.2d at 706, 710-11; *Skidmore*, slip op. at 32. *Used in:* Ch. 5.

**Technological protection measure (TPM).** A measure that "effectively controls access to a work," meaning one that "in the ordinary course of its operation, requires the application of information, or a process or a treatment, with the authority of the copyright owner, to gain access to the work." DRM, encryption and authentication handshakes are examples. *Source:* § 1201(a)(3)(B); *Reimerdes*, 111 F. Supp. 2d at 317-18; *Lexmark*, 387 F.3d at 546-49. *Used in:* Ch. 7; § 12.8.

**Transformative use.** Under factor one, the question is "whether and to what extent" the use "has a purpose or character different from the original." If an original and a secondary use "share the same or highly similar purposes, and the secondary use is of a commercial nature, the first factor is likely to weigh against fair use, absent some other justification." *Source:* *Warhol*, slip op. at 16, 19; *Connectix*, 203 F.3d at 606 ("modestly transformative"). *Used in:* §§ 4.5, 12.5, 12.7.

**Triennial rulemaking.** Every three years the Librarian of Congress, on the Register of Copyrights' recommendation, grants temporary exemptions from the § 1201(a)(1) ban for classes of works whose users are adversely affected. Exemptions do not cover trafficking. *Source:* § 1201(a)(1)(C)-(E); 37 C.F.R. § 201.40 (2024); 91 Fed. Reg. 67,788 (proposed Oct. 28, 2026). *Used in:* § 7.5.

**Vicarious infringement.** Liability for "profiting from direct infringement while declining to exercise a right to stop or limit it." *Cox* did not decide vicarious liability; certiorari was granted only on contributory liability. *Source:* *Grokster*, 545 U.S. at 930; *Cox*, slip op. at 2, 6 (certiorari granted on contributory liability; Sony's petition on vicarious liability denied). *Used in:* § 8.4.

**Volitional conduct.** The requirement that a direct infringer's own conduct cause the infringing copy. In *Daybreak*, instructing users to copy their client files into the emulator's folder was treated as likely volitional, direct infringement by the defendants. *Source:* *Daybreak*, slip op. at 14-15. *Used in:* §§ 5.5, 12.6.

**§ 1201(f) (reverse-engineering exemption).** Permits a person who has "lawfully obtained the right to use a copy of a computer program" to circumvent "for the sole purpose of identifying and analyzing those elements of the program that are necessary to achieve interoperability of an independently created computer program with other programs," and permits developing and sharing means or information for interoperability, in each case only to the extent it is not infringement. *Source:* § 1201(f)(1)-(4). *Used in:* § 7.4; §§ 12.8, 12.14.

# 4. Issue I: Decompiling Itself

**Bottom line.** In the Ninth Circuit, decompiling a lawfully acquired game to reach its unprotected functional elements is fair use when disassembly is necessary and the reason is legitimate. That is a holding. Elsewhere in the U.S. it is strong persuasive authority. It covers the act of analysis, not what you later publish.

## 4.1 Why decompiling raises a copyright question

Decompiling makes copies. Loading, disassembling and translating a program reproduces it, and translation can be an adaptation. The copyright owner holds the exclusive rights to reproduce the work and to prepare derivative works.[^22] Without a defense, even private study would be infringement. Fair use is that defense. The statute lists "scholarship, or research" among its examples and directs courts to weigh four factors.[^23] *Sega* confirmed that copies made during reverse engineering ("intermediate copying") can infringe "regardless of whether the end product of the copying also infringes."[^24]

## 4.2 *Sega* and *Connectix*: what they held

**Sega v. Accolade (9th Cir. 1992).** Accolade bought a Genesis console and three Sega cartridges, disassembled the code to learn the console's compatibility requirements, and then wrote its own games. The Ninth Circuit reversed a preliminary injunction and held:

> "\[W\]here disassembly is the only way to gain access to the ideas and functional elements embodied in a copyrighted computer program and where there is a legitimate reason for seeking such access, disassembly is a fair use of the copyrighted work, as a matter of law."[^25]

The court found that Accolade copied "for a legitimate, essentially non-exploitative purpose," and explained the public benefit: "It is precisely this growth in creative expression, based on the dissemination of other creative works and the unprotected ideas contained in those works, that the Copyright Act was intended to promote."[^26]

*What was held, read narrowly.* The holding is a fair-use ruling on intermediate copies made by a purchaser, for the purpose of learning interface requirements, where the only Sega code in Accolade's finished games was a header file of about twenty to twenty-five bytes needed to unlock the Genesis III console, which the court found functional. The phrase "as a matter of law" is the court's, but the posture was an appeal from a preliminary injunction. Two qualifications in the opinion matter: the court did not "intend to suggest that disassembly is always the only available means of access" (n.8), and it said its conclusion "does not, of course, insulate Accolade from a claim of copyright infringement with respect to its finished products."[^27]

**Sony v. Connectix (9th Cir. 2000).** Connectix "purchased a Sony PlayStation console and extracted the Sony BIOS," copied it repeatedly while reverse engineering, and built the Virtual Game Station, a PC program that played PlayStation games. The Ninth Circuit held that "Connectix's intermediate copying and use of Sony's copyrighted BIOS was a fair use for the purpose of gaining access to the unprotected elements of Sony's software," found the product "modestly transformative" because it created a new platform, and called Connectix "a legitimate competitor in the market for platforms." It reversed the preliminary injunction.[^28]

*What was held, read narrowly.* The ruling covers intermediate copies of the BIOS. The final emulator contained no Sony code; Sony did not claim it did. *Connectix* is strong authority for an emulator or engine that people use to play games they own on new systems, but it says nothing about publishing decompiled code.

## 4.3 *Atari*, *Bateman* and *Google*: support, and its limits

**Atari v. Nintendo (Fed. Cir. 1992), applying Ninth Circuit law.** "An author cannot acquire patent-like protection by putting an idea, process, or method of operation in an unintelligible format and asserting copyright infringement against those who try to understand that idea, process, or method of operation." "\[R\]everse engineering, untainted by the purloined copy of the 10NES program and necessary to understand 10NES, is a fair use."[^29] But Atari *lost*: the court affirmed a preliminary injunction against it, because Atari had obtained Nintendo's source code from the Copyright Office by misrepresentation, and its own chip contained instructions that served no purpose except to match Nintendo's.[^30] *Atari* is a Federal Circuit opinion predicting Ninth Circuit law, so it binds no regional circuit.

**Bateman v. Mnemonics (11th Cir. 1996).** The sentence "We find the *Sega* opinion persuasive" appears in footnote 18, which offers guidance for the remand and begins "\[a\]lthough the issue is not directly before us on appeal." It is dicta. The same footnote observes that *Atari*'s "highly unusual factual posture seems to limit its precedential value."[^31] *Bateman*'s actual holdings concern jury instructions on filtering unprotected elements (Chapter 5).

**Google v. Oracle (U.S. 2021).** The Supreme Court did not decide reverse engineering. Its only treatment of *Sega* and *Connectix* is in a string of citation parentheticals: *Connectix* "(applying fair use to intermediate copying necessary to reverse engineer access to unprotected functional elements within a program)" and *Sega* "(holding that wholesale copying of copyrighted code as a preliminary step to develop a competing product was a fair use)."[^32] The Court cites them approvingly, but the parentheticals describe; they do not adopt either case's rule as the Court's own.

**The treatise and the commentary.** Nimmer states that "\[t\]he courts have consistently upheld reverse engineering for the purpose of achieving interoperability as fair use—albeit within parameters."[^33] A student essay on the *Super Mario 64* decompilation concludes that "as a general rule, the reverse engineering of software in and of itself is a fair use when done to understand non-visible concepts. Most legal issues depend on what is done with the reverse engineered code."[^34] Both are commentary, not authority.

## 4.4 The conditions you must meet

The analysis-step cases come with conditions. Each maps to a practice:

1. **An authorized copy.** In *Sega* and *Connectix*, the reverse engineers bought what they studied; that was a fact of each case, not a stated element. The element comes from *Atari*: "\[t\]o invoke the fair use exception, an individual must possess an authorized copy of a literary work."[^35] *Practice: buy the game, keep the receipt, and never work from leaked builds or ROM dumps of unknown origin.* Whether a EULA breach makes a purchased copy "unauthorized" is unsettled and is not what *Atari* held.

2. **Necessity and a legitimate purpose.** *Sega* requires that disassembly be "the only way" to reach the functional elements and that there be "a legitimate reason."[^36] *Connectix* applied the necessity element to the elements sought, not to each method of copying.[^37] *Practice: record why the information was not available from published specifications, documentation or black-box observation.*

3. **No copying beyond what is needed.** "Any copying beyond that necessary to understand the 10NES program was infringement."[^38] *Practice: keep decompiler output private and treat it as work in progress; do not paste it into shipped code.*

4. **The analysis step only.** The holdings cover intermediate copies, not the finished product (§ 4.2). Chapters 5 and 8 address the product.

## 4.5 *Warhol* and the purpose of the use

*Andy Warhol Foundation v. Goldsmith* (2023) refocused factor one on purpose. The question is "whether and to what extent" the use "has a purpose or character different from the original," and where an original and a secondary use "share the same or highly similar purposes, and the secondary use is of a commercial nature, the first factor is likely to weigh against fair use, absent some other justification."[^39]

Studying code to learn how it works has a different purpose from playing the game, which supports the analysis step. A finished product that simply substitutes for the game is harder to defend. *Warhol* did not mention *Sega* or *Connectix*. It did discuss *Google* in footnote 8, explaining that Google's commercial use was justified because it put Sun's code to a "distinct and different" use, copying "only insofar as needed."[^40] **That *Connectix* "survives" *Warhol* is an argument, not a holding.** It is a good argument, because the reverse-engineering cases rest on access to unprotected elements rather than on transformation of expression. Projects should be able to say plainly what new purpose they serve: new platforms, bug fixes, accessibility, modding, preservation of play on modern systems.

## 4.6 Section 117 and *Vernor*: a weak backup

Section 117(a) lets "the owner of a copy of a computer program" make a copy or adaptation that is "an essential step in the utilization of the computer program in conjunction with a machine" and used "in no other manner," or an archival copy.[^41] It has two problems. It is narrow, and it requires *ownership*. On the first point, *Sega* held that § 117 "does not purport to protect a user who disassembles object code, converts it from assembly into source code, and makes printouts and photocopies of the refined source code version" (977 F.2d at 1520). Under *Vernor*, binding in the Ninth Circuit, a user is a licensee, not an owner, where the copyright owner "(1) specifies that the user is granted a license; (2) significantly restricts the user's ability to transfer the software; and (3) imposes notable use restrictions."[^42] The KOTOR II retail license says the software is "non-exclusively licensed (not sold) to you," and GOG's User Agreement grants a personal "licence" to use GOG content and says that content "cannot be shared with, sold, gifted or transferred to anyone else."[^43] In the Ninth Circuit, a KOTOR buyer is therefore likely a licensee who cannot rely on § 117. Other circuits use different tests, and *Vernor* involved physical discs sold under a license that reserved title, so applying it to a download extends it. For an *owner*, the Fifth Circuit read § 117 generously: a copy loaded into memory to analyze a program was "created as an essential step in the utilization" of it (*Vault*, 847 F.2d at 261). Treat § 117 as a bonus. Fair use is the foundation.

## 4.7 KOTOR application

Disassembling a purchased GOG copy of KOTOR in Ghidra, to learn how the executable reads its file formats and runs its game loop, fits the *Sega*/*Connectix* pattern: an authorized copy, functional elements, and a legitimate purpose. The remaining legal questions concern what you *publish* (Chapter 5), the license you accepted (Chapter 6), and DRM on non-GOG builds (Chapter 7).

**Confidence:** Binding in one circuit (Ninth) for the analysis step; Argument elsewhere.

# 5. Issue II: The Code You Write Afterward

**Bottom line.** Your engine, tool or mod infringes only if it copies protected expression. Functional elements, file formats and elements dictated by compatibility can be reused, but U.S. law has no per se rule that interfaces or formats are free. A clean room is not required; it is evidence. Publishing a byte-matching decompilation has never been ruled on and is the highest-risk output.

## 5.1 Expression versus function

Copyright never protects "any idea, procedure, process, system, method of operation, concept, principle, or discovery."[^44] The cases apply that rule to software in different ways, and each must be read for what it actually decided:

- ***Altai* (2d Cir. 1992).** The court adopted the abstraction-filtration-comparison test. It breaks a program "into its constituent structural parts" and sifts out "incorporated ideas, expression that is necessarily incidental to those ideas, and elements that are taken from the public domain" before any comparison. Elements dictated by "compatibility requirements of other programs with which a program is designed to operate in conjunction" are filtered out. *Posture:* review of a bench-trial judgment that Altai's rewritten program (OSCAR 3.5) did not infringe; affirmed. Liability for the earlier, copied version (OSCAR 3.4) was not on appeal. On rehearing, the panel vacated the trade-secret preemption ruling; Judge Altimari concurred in part and dissented from that part.[^45]

- ***Bateman* (11th Cir. 1996).** The court reversed a jury verdict because the instructions did not let the jury filter unprotected elements, and it held that "external considerations such as compatibility may negate a finding of infringement." It also said: "It is an incorrect statement of the law that interface specifications are not copyrightable as a matter of law." *Bateman* does **not** stand for the proposition that interfaces are free.[^46]

- ***Lotus* (1st Cir. 1995).** "We hold that the Lotus menu command hierarchy is an uncopyrightable 'method of operation.'" The Supreme Court affirmed by an equally divided Court (4-4, Justice Stevens not participating), which carries no national precedential weight.[^47]

- ***SAS v. World Programming* (Fed. Cir. 2023), applying Fifth Circuit law.** The Federal Circuit affirmed the Eastern District of Texas's dismissal after a copyrightability hearing. Its holding is about burden and proof: once the defendant showed that the asserted elements were unprotectable, SAS had to show protectable expression after filtration, and it "failed to establish that the elements it asserted to have been infringed were copyrightable expressions." Judge Newman dissented. It is not a holding that SAS's language or outputs are uncopyrightable as a matter of law.[^48]

- ***Google v. Oracle* (U.S. 2021).** The Court *assumed*, "purely for argument's sake," that the Java declaring code was copyrightable, and held that "where Google reimplemented a user interface, taking only what was needed to allow users to put their accrued talents to work in a new and transformative program, Google's copying of the Sun Java API was a fair use of that material as a matter of law."[^49] It decided fair use, on a jury record, for declaring code. It did not decide copyrightability, and it did not concern implementing code, game art or story.

- **EU (*SAS*, CJEU Grand Chamber 2012).** "\[N\]either the functionality of a computer program nor the programming language and the format of data files used in a computer program in order to exploit certain of its functions constitute a form of expression of that program." To hold otherwise "would amount to making it possible to monopolise ideas, to the detriment of technological progress and industrial development."[^50] Two limits in the same judgment matter for decompilers: copying the part of the source or object code that implements the language or file format, and using it to build similar elements, "would be liable to constitute partial reproduction" (¶ 43); and the language and formats might still be protected as ordinary works under the InfoSoc Directive (¶ 45). WPL, the defendant, had not decompiled anything (¶ 44).

An engine reimplementation that copies only what it needs to read the original game's data files, honor its scripting interfaces and reproduce its rules is the closest gaming analogue to *Google*. That is an inference from the cases, graded **Argument**.

## 5.2 Independent creation, access and the clean room

**Why it matters.** Copyright protects only against copying. Copying "may be inferred where a plaintiff establishes that the defendant had access to the copyrighted work and that the two works are substantially similar."[^51] People who have read decompiled code have access. And copying need not be conscious: in *Bright Tunes*, George Harrison "had access" to "He's So Fine," and his song infringed, "no less so even though subconsciously accomplished." The Second Circuit affirmed liability in *ABKCO*.[^52]

**What courts have said about clean rooms.**

- *Sega* defined the practice ("Programmers in clean rooms are provided only with the functional specifications for the desired program") and **rejected** the district court's view that Accolade should have used one instead of disassembling, because a clean room still requires someone to learn the functional specifications first.[^53]

- *Altai* never uses the phrase "clean room." Its rewrite was a post-suit remediation: the programmer who had copied was "entirely excluded from the process," and eight programmers who had not worked on the copied version rewrote it.[^54] The court affirmed a finding of non-infringement on that record; it did not hold that the procedure was required or sufficient.

- *NEC v. Intel* (N.D. Cal. 1989): the court reportedly said that NEC's "Clean Room microcode constitutes compelling evidence that the similarities between the NEC microcode and the Intel microcode resulted from constraints." The decisive ruling was Intel's forfeiture of copyright by distributing copies without notice. The full opinion could not be obtained from a free source, so the quotation and pin are taken from search-index text of the opinion and of law-review articles quoting it \[unverified\].[^55]

- *Skidmore* (9th Cir. 2020) (en banc) abrogated the inverse-ratio rule: "access, however, in no way can prove substantial similarity."[^56] A heavy exposure to the original does not lower the plaintiff's burden to prove substantial similarity of protected expression.

**What the clean room does.** It builds proof of independent creation. Separating the people who study the binary (and write specifications) from the people who write code (and see only the specifications) answers the access-plus-similarity inference directly. Its value depends on records: who saw what, when, and what was passed across.

## 5.3 Unnecessary details are proof of copying

The evidence also cuts the other way. In *Atari*, Atari's chip contained instructions that Nintendo had deleted from its own program and that served no purpose. "These unnecessary instructions strongly suggest that the Rabbit program is substantially similar to the 10NES program," and "suggest copying, not independent creation."[^57] *Practice: do not carry over the original's quirks, names, comments, ordering or dead code unless compatibility truly requires them, and record why when it does.*

## 5.4 Three kinds of output

| **Output**                                                                                               | **Legal posture**                                                                                                                                                                          | **Authority**                              | **Confidence**          |
|----------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------|-------------------------|
| **Engine reimplementation from specifications** (reone model: new code, reads the user's own data files) | Strongest. Copies function and formats, not expression.                                                                                                                                    | *Google*; *Altai*; CJEU *SAS*; *Connectix* | Argument (strong)       |
| **Tools, file-format documentation, labels, symbol maps** (e.g., a Ghidra database)                      | Unsettled. Names, types and addresses are largely functional, but a database derived from the executable may embed protected code.                                                         | No direct authority                        | Open                    |
| **Matching decompilation published as source** (recompiles to the original binary)                       | Highest risk. A student essay concedes such a translation is "unambiguously, a derivative work" and rests on fair use. Nintendo's notices claim "\[t\]he entire repository is infringing." | Godfrey at 6; Nintendo notice (Ch. 9)      | Open (no merits ruling) |

Godfrey argues that publishing the *Super Mario 64* decompilation is likely fair use because it is non-commercial and requires the user's own ROM. He concedes that it is "unlikely that it would be considered transformative" and that distributing a "precompiled modified version (with all the missing assets included) is tantamount to piracy."[^58] No court has decided the question.

## 5.5 *Daybreak v. Takahashi*: the first ruling on a "clean-room" game emulator

In September 2025, Chief Judge Bashant of the Southern District of California granted a preliminary injunction against *The Heroes' Journey* (THJ), an *EverQuest* server emulator whose developers said it was built on "fan-written, clean-room, reverse engineered, open-source code."[^59] What the order held (likelihood of success only):

- ***Sega* distinguished, not rejected.** The court called *Sega* "the seminal case on 'intermediate copying'" but found it "not controlling" because, "\[u\]nlike in *Sega*," the defendants "copy and exploit Daybreak's expressive audiovisual assets": character models, textures, spell effects and interface elements, "nearly wholesale."[^60]

- **Bring-your-own-assets setup did not help.** THJ's install instructions told users to copy the *EverQuest* client files from their Steam folder into a new THJ folder and modified files there. The court found that "\[b\]y requiring this step, Defendants infringe," and that the volitional-conduct requirement for *direct* infringement was likely satisfied.[^61]

- **§ 1201.** Changing the server address in the client's configuration file and bypassing login verification was likely circumvention of an access control, even though THJ never contacted Daybreak's servers (Chapter 7).[^62]

- **Fair use failed on all four factors**, given the "extensive copying of Daybreak's individual and dynamic non-literal elements" to "operate a competing game."[^63]

- **Donations counted as revenue, and tolerance was no defense.** THJ took in about \$100,000 a month through a "donation" system (slip op. at 1-2, 29-30). The court rejected an estoppel defense built on Daybreak's tolerance of other emulators, including its written agreement with one of them (*id.* at 19-21).

- **The injunction reaches code.** It bars "maintaining any public or private repositories containing code for THJ" (slip op. at 30).

*Limits.* It is a district-court preliminary injunction, binding only on the parties, on an expert-heavy record that the defendants contested. Later history was not reviewed \[unverified\]. Its lesson for open-source projects is concrete: **an engine should read the user's installed files where they are, and should not instruct users to copy, move or modify the game's files.** Projects that host servers for online games face § 1201 and direct-infringement exposure that offline engines do not.

## 5.6 KOTOR application

reone is the model of the first row of the table: specifications and observation, original code, and users supply their own game. The KOTOR Ghidra project sits in the second row; its statement that it is not "Kotor's Source Code" is a sensible position, but whether a database derived from the commercial executable reproduces protected expression is open. A KOTOR matching decompilation would sit in the third row.

# 6. Issue III: EULAs and Preemption

**Bottom line.** In the U.S., the license you accepted is the largest legal risk to reverse engineering. Two federal appellate decisions enforced no-reverse-engineering terms, but neither decided the broad question whether a contract can override fair use for everyone. That question is open. Contracts bind only the people who accepted them.

## 6.1 Decisions that enforced no-reverse-engineering terms

**Bowers v. Baystate (Fed. Cir. 2003), predicting First Circuit law; 2-1 on this issue.** After a jury verdict for Bowers, the Federal Circuit held that a shrinkwrap license's prohibition on reverse engineering was not preempted, concluding that "the First Circuit would find that private parties are free to contractually forego the limited ability to reverse engineer a software product under the exemptions of the Copyright Act."[^64] Judge Dyk dissented on preemption, objecting to "holding that shrinkwrap licenses that override the fair use defense are not preempted by the Copyright Act," and wrote that "\[a\] state is not free to eliminate the fair use defense." He would nonetheless allow "freely negotiated" agreements to waive it; his objection was to standard-form shrinkwrap terms.[^65] Two parts of the majority opinion help reverse engineers. The majority "left untouched" *Atari*'s conclusions on reverse engineering as fair use, so *Bowers* decides contract law only. It also called the damages for "merely discerning non-protected code" "arguably de minimus," although the jury had awarded \$3,831,025 on the contract claim against a direct competitor (320 F.3d at 1322, 1325-26). *Bowers* binds no regional circuit; its prediction of First Circuit law has not been confirmed by the First Circuit.

**Davidson & Associates v. Jung (8th Cir. 2005).** The court enforced Blizzard's terms against the developers of bnetd, a Battle.net server emulator: "By signing the TOUs and EULAs, Appellants expressly relinquished their rights to reverse engineer."[^66] *Davidson is often described as holding that a EULA waived fair use. That overstates it.* In footnote 9, the court explains that the appellants had argued preemption and fair use in their briefs but "at oral argument, Appellants conceded that the only remaining issue was whether the breach of contract claims conflicted with the interoperability exception contained in the DMCA." The holding is therefore narrow: on those concessions, the contract terms did not conflict with § 1201(f).[^67]

**ProCD v. Zeidenberg (7th Cir. 1996).** *ProCD* enforced a shrinkwrap license on a database and explained why contracts usually escape § 301 preemption: "A copyright is a right against the world. Contracts, by contrast, generally affect only their parties; strangers may do as they please, so contracts do not create 'exclusive rights.'" It added, in passing, that clauses forbidding disassembly "serve the same procompetitive functions as does the law of trade secrets," but it refused a per se rule: "we think it prudent to refrain from adopting a rule that anything with the label 'contract' is necessarily outside the preemption clause."[^68] The disassembly remark is dicta; *ProCD* involved no reverse engineering and did not address fair use.

## 6.2 The counterweights

- ***Vault v. Quaid* (5th Cir. 1988).** The court held that a Louisiana statute authorizing anti-decompilation terms "conflicts with the rights of computer program owners under § 117," and so "at least this provision of Louisiana's License Act is preempted by federal law, and thus that the restriction in Vault's license agreement against decompilation or disassembly is unenforceable."[^69] *What was held:* conflict preemption of a specific *state statute*, measured against § 117 rights of an *owner*. It predates the DMCA and *Vernor*-style licensee analysis. Commentators describe *Vault* and *Bowers* as a circuit split; that is fair as a description of tension, but they decided different questions (a state statute versus a private contract), so the "split" label is contestable.[^70]

- **Covenant versus condition (*MDY*, 9th Cir. 2010).** "\[F\]or a licensee's violation of a contract to constitute copyright infringement, there must be a nexus between the condition and the licensor's exclusive rights of copyright."[^71] Breaking a mere covenant (a promise) is breach of contract. That matters for remedies: a copyright plaintiff can seek statutory damages (Take-Two's re3 complaint demanded "maximum statutory damages of \$150,000 for each work infringed"), while a contract plaintiff must generally prove actual loss.[^72] Publishers still frame license breaches as infringement; Take-Two's December 2026 notices said a repository "exceeds the license ... constituting copyright infringement."[^73] Under *MDY*, that label does not decide the question.

- **Contracts bind only their parties.** *ProCD*'s own logic means a license does not bind "strangers." A contributor who never accepted the game's license and works only from written specifications is in a different position from the person who clicked "I agree" and ran the decompiler. That is a structural reason to use a two-team process.

- **Statutory carve-outs in the licenses themselves.** Many licenses carve out what the law allows (§ 6.4), so read yours.

- **The *SAS* contract verdict.** In a separate action in the Eastern District of North Carolina, SAS pursued breach-of-license, fraud and unfair-trade-practice claims against World Programming; the Federal Circuit's 2023 opinion summarizes that those claims went to trial and that a jury found World Programming liable for fraudulent inducement and unfair trade practices, with damages of \$79,129,905 after trebling.[^74] The case shows that license terms (in that case, a learning-edition license's restrictions) can be enforced even where copyright claims fail. The Fourth Circuit's opinion in that action was not reviewed for this guide \[unverified\].

## 6.3 Clicked versus never clicked

The enforcement cases all involve a person who accepted the license (by shrinkwrap, clickwrap or signature). Nothing in them binds someone who never did. In practice:

- **The person who accepted** a no-reverse-engineering clause and decompiles is exposed to a contract claim in jurisdictions following *Bowers* and *Davidson*, regardless of fair use (Rule 6).

- **A contributor who never accepted** the license and works only from specifications or published documentation faces no contract claim. Copyright claims still depend on what they copy.

- **A user who installs the game to run an engine** accepts the license and must comply with its use terms, but running a reimplementation on lawfully installed data is a different act from reverse engineering.

## 6.4 What the KOTOR licenses say

- **KOTOR II retail license (LucasArts).** "You may not: ... (3) modify or prepare derivative works of the Software, except as otherwise may be allowed herein; ... (6) design or distribute unauthorized levels; (7) reverse engineer the Software, derive source code, or otherwise attempt to reconstruct or discover any underlying source code, ideas, algorithms, file formats, programming or interoperability interfaces of the Software by any means whatsoever, except to the extent expressly permitted by law despite a contractual provision to the contrary, and then only after you have notified LucasArts in writing of your intended activities." It also says: "You may not circumvent or attempt to circumvent any technological measures in the Software."[^75] Clause (7) has a built-in exception for rights the law makes non-waivable (as in the EU and UK, Chapter 10), but it conditions that exception on written notice. Whether the notice condition is enforceable where EU or UK law voids contrary terms is a question for a lawyer. Whether the GOG installer shows the same text was not verified \[unverified\].

- **GOG.** GOG's User Agreement says that what you can do with a game, including to "reverse engineer, decompile, disassemble, or create derivative works of it," "depends on what the GOG content rights holder allows you to do (GOG can't grant such rights)." It also says that where a game's EULA and GOG's agreement are inconsistent, "this Agreement wins," and that for "fan mods" and other fan work "you need to check with the content owner."[^76] An older (2014) GOG agreement asked users not to reverse engineer "GOG services or GOG content – unless you're allowed in this Agreement or by the law in your country."

- **Steam.** Section 2.G of the Steam Subscriber Agreement (revision of Sept. 10, 2026) bars decompiling, reverse engineering and derivative works "\[e\]xcept as otherwise permitted under this Agreement (including any Subscription Terms or Rules of Use), or under applicable law notwithstanding these restrictions."[^77]

## 6.5 Practice points

1. Read the license for each storefront version before anyone studies it, and save a dated copy.

2. Have the people who accepted the license write *specifications*, not code.

3. Prefer black-box observation, which EU law protects even against contract (Chapter 10), and published format documentation (reone relies on "file format specification provided by BioWare").[^78]

4. Where contributors live in the EU or UK, their statutory rights may override the license, so record who did what, and where.

5. Never redistribute the game, which every license forbids and copyright law independently protects.

**Confidence:** Open nationally (contract override of fair use); Binding in one circuit (Eighth) for *Davidson*'s narrow conflict holding; Binding in one circuit (Ninth) for the covenant/condition rule.

# 7. Issue IV: DMCA § 1201, a Separate Wall

**Bottom line.** Circumventing an access control, or trafficking in a tool that does, is a violation separate from copyright infringement. In the Second Circuit, fair use is no defense to it; in the Ninth Circuit the question is expressly open. DRM-free copies avoid most § 1201 questions. Distributing keys, decryptors or DRM strippers is the most dangerous thing a project can do.

## 7.1 The statute, and why fair use may not help

Section 1201(a)(1)(A) provides: "No person shall circumvent a technological measure that effectively controls access to a work protected under this title." Sections 1201(a)(2) and (b)(1) separately ban trafficking in circumvention tools.[^79] Section 1201(c)(1) says that nothing in § 1201 affects defenses to *infringement*, including fair use. Courts have read that to mean what it says and no more:

- **Second Circuit (holding).** *Corley* read § 1201(c)(1) as confirming that the DMCA "targets the circumvention of digital walls guarding copyrighted material (and trafficking in circumvention tools), but does not concern itself with the use of those materials after circumvention has occurred," and rejected fair use as a defense to the trafficking claims before it.[^80] It also held that a DVD buyer has authority to *view* a DVD, not to *decrypt* it, so buying a copy does not authorize circumvention.[^81]

- **D.C. Circuit (description, in a First Amendment case).** *Green* rejected facial First Amendment challenges to § 1201 (the plaintiffs had voluntarily dismissed their as-applied claims). In describing the statute, it said that one who circumvents "to make fair use of the work is immunized by the fair use defense from liability for infringing the copyright. But, unless an anticircumvention exemption applies, her conduct may nonetheless violate the DMCA's anticircumvention provision."[^82] That sentence describes the statute; *Green* did not decide a fair-use defense to § 1201. ***Corley* is the authority for the proposition that fair use is no defense.**

- **Ninth Circuit (expressly open).** *MDY*: "we too leave open the question whether fair use might serve as an affirmative defense to a prima facie violation of § 1201."[^83]

## 7.2 The infringement-nexus split

- **Ninth Circuit: no nexus.** *MDY* "decline\[d\] to adopt an infringement nexus requirement," holding that "Congress created a distinct anti-circumvention right under § 1201(a) without an infringement nexus requirement."[^84]

- **Federal Circuit: nexus required.** *Chamberlain* read § 1201 to prohibit "only forms of access that bear a reasonable relationship to the protections that the Copyright Act otherwise affords copyright owners."[^85] It left fair use open (n.14), did not reach § 1201(f) (n.15), and reserved whether circumventing to make a use that a contract prohibits creates DMCA liability (n.17). Footnote 17 matters for games, because game licenses restrict reverse engineering by contract.

- **Other circuits.** The D.C. Circuit noted in 2024 that no other circuit has adopted *Chamberlain*'s nexus requirement.[^86] Outside the Ninth and Federal Circuits, the question is formally open but trending against a nexus.

## 7.3 What counts as an effective access control

The statute defines an effective access control as one that "in the ordinary course of its operation, requires the application of information, or a process or a treatment, with the authority of the copyright owner, to gain access to the work."[^87] The cases mark out the edges:

- ***Lexmark* (6th Cir. 2004).** Section 1201 "does not naturally extend to a technological measure that restricts one form of access but leaves another route wide open": the printer program could be read directly from the chip's memory, so the authentication sequence did not control access to it. The court also said that a weak lock can still count (a measure need not be impossible to defeat), and analyzed game-like code on "two planes" (literal code versus what it displays). Judge Feikens dissented in part as to the Toner Loading Program (on both copyrightability and the DMCA claim), and the posture was a preliminary injunction.[^88]

- ***MDY* (9th Cir. 2010).** Blizzard's Warden was an effective access control as to World of Warcraft's *dynamic non-literal elements* (the game as experienced online), but not as to the literal code or individual assets on the user's disk, which a user could access without encountering Warden.[^89]

- ***Daybreak* (S.D. Cal. 2025) (preliminary injunction).** Server-side account verification and continuing authorization checks were likely effective access controls. Editing the client's server address to redirect it to the emulator's server, and bypassing the login process, was likely circumvention, even though the emulator never contacted Daybreak's servers. The court was "skeptical of a reading of the statute that would impose a requirement of attempted or direct interaction with the copyright holder's servers."[^90]

**Compilation is not encryption.** Ordinary machine code on a DRM-free disc or download requires no "information, ... process or ... treatment, with the authority of the copyright owner" to read. One practitioner article suggests that decompilers "bypassed two levels of technical measures" in working through compiled and obfuscated code.[^91] No case in the sources adopts that theory, and the statutory definition cuts against it. Nintendo's own Rhythm Tengoku notice answered "No" when asked whether it claimed any technological measure controlling access.[^92] **Confidence:** Argument.

## 7.4 The § 1201(f) interoperability exemption

Section 1201(f)(1) permits "a person who has lawfully obtained the right to use a copy of a computer program" to circumvent "for the sole purpose of identifying and analyzing those elements of the program that are necessary to achieve interoperability of an independently created computer program with other programs, and that have not previously been readily available to the person engaging in the circumvention." Section 1201(f)(2) permits developing the means to do so, and § 1201(f)(3) permits sharing the information or means "solely for the purpose of enabling interoperability of an independently created computer program with other programs," in each case only "to the extent" it is not infringement and does not violate other law.[^93]

How courts have read it:

- ***Davidson* (8th Cir.):** no § 1201(f) where the bnetd server let unauthorized copies play, because "circumvention in this case constitutes infringement."[^94]

- ***Reimerdes* (S.D.N.Y. 2000), aff'd as *Corley*:** § 1201(f)(3) permits sharing information "solely for the purpose" of interoperability, and does not cover "public dissemination of means of circumvention" on a website; DeCSS was also not developed "for the sole purpose" of interoperability.[^95] A district-court reading, so Argument outside that case.

- ***Lexmark* (6th Cir.):** § 1201(f) was potentially available, "at least in the preliminary injunction context."[^96]

- ***MDY*** (n.19) and ***Chamberlain*** (n.15) did not reach § 1201(f).[^97]

## 7.5 Exemptions: real, but not for modding (yet)

The Librarian of Congress's 2024 exemptions include video games, but only (i) to restore play of lawfully acquired "complete games" after the copyright owner "has ceased to provide access to an external computer server necessary to facilitate an authentication process," and (ii) for preservation by eligible libraries, archives and museums of games "no longer reasonably available in the commercial marketplace."[^98] Neither covers decompiling, overhauls or engine reimplementations, and exemptions never cover trafficking.[^99]

In the 2027 rulemaking, the Register "intends to recommend renewal" of the video-game exemption. Two new video-game proposals are pending: **Class 9** (operating-system incompatibility, for DRM such as SafeDisc that "no longer work\[s\] on modern versions of \[Windows\]"; the Office notes it rejected a "substantively identical proposal" last cycle for lack of record) and **Class 10** (network play through "independently implemented replacement network infrastructure"). No proposed class covers decompiling or modding offline games. Initial comments are due **December 7, 2026** (two days after this guide's date), responses February 22, 2027, and replies March 22, 2027.[^100] Communities that want a modding or interoperability exemption must build a record and ask for one.

## 7.6 Server emulators

*Davidson* (bnetd) and *Daybreak* (THJ) are both server-emulator cases, and both went against the emulator. In *Davidson*, the decisive facts were the clicked terms and play by unauthorized copies; in *Daybreak*, copied assets, client modification and login bypass. An offline engine reimplementation that never touches authentication differs on every one of those facts. A project that builds replacement servers should treat § 1201 as its central legal risk, watch the Class 10 proceeding, and get counsel.

## 7.7 Engineering around § 1201

1. **Start from DRM-free copies.** GOG's KOTOR II page reads: "DRM FREE. No activation or online connection required to play."[^101] On such a copy there may be no access control to circumvent. (The KOTOR II license separately forbids circumvention as a matter of contract.)

2. **Be careful with DRM builds.** The Deadlystream author explains that "the steam version has DRM, which for one means, that we need to do our patching at runtime (after steam DRM decrypts everything)."[^102] Whether attaching to a process after the DRM has decrypted it is "circumvention" is unresolved. Do not build a project's core workflow around it.

3. **Never distribute keys, DRM strippers or decryptors.** Trafficking is the publishers' strongest claim, as *Yuzu* illustrates (Chapter 9), and *Cox* does not reach it.

4. **Do not redirect or spoof authentication.** *Daybreak* treated a changed server address and bypassed login as likely circumvention.

5. **Document the interoperability purpose** to keep § 1201(f) available if a DRM question ever arises.

**Confidence:** Firm (separate violation; trafficking ban); Binding in one circuit (Second) on fair use as no defense; Open in the Ninth Circuit; circuit split on nexus.

# 8. Issue V: Game-Specific Limits

**Bottom line.** Games are not like the business software in *Altai* or *Google*. Most of their value is creative expression: art, audio, writing, characters and world. That is where game cases bite. Changing a game as it runs, without embodying its expression, is not a derivative work in the Ninth Circuit; shipping its assets, or telling new stories with its characters in its world, likely is.

## 8.1 Runtime modification: *Galoob* and *Datel*

***Galoob v. Nintendo* (9th Cir. 1992).** After a bench trial, the district court held that the Game Genie, a device that altered values in Nintendo games as they ran, did not infringe. The Ninth Circuit affirmed: "A derivative work must incorporate a protected work in some concrete or permanent form." The Game Genie "is useless by itself, it can only enhance, and cannot duplicate or recast, a Nintendo game's output." And "a party who distributes a copyrighted work cannot dictate how that work is to be enjoyed."[^103]

*Limits.* Judge Rymer concurred only in the judgment, "for reasons stated by the district court," so she did not join the panel's reasoning.[^104] The panel also discussed fair use, but *Micro Star* later said that "the fair use analysis in *Galoob* was not necessary and therefore is clearly dicta."[^105] The binding rule is the derivative-work holding, not the fair-use discussion.

***Sony v. Datel* (CJEU 2024).** The EU reached a parallel result for memory-editing tools. Protection under the Software Directive is limited "to the literal expression of the computer program" in its source and object code, and "the content of the variable data transferred by a protected computer program to the RAM of a computer and used by that program in its running does not fall within the protection conferred by that directive, in so far as that content does not enable such a program to be reproduced or subsequently created."[^106] *Limits.* *Datel* is a runtime-data (cheat tool) case, not a decompilation case, and the Court declined to consider whether the game's audiovisual elements are protected under the general copyright directive (¶ 29).

## 8.2 Embodied expression: *Micro Star*

***Micro Star v. FormGen* (9th Cir. 1998)** is the limit, and Nintendo now cites it against decompilation projects.[^107] Micro Star sold a CD of 300 user-made *Duke Nukem 3D* levels. The level (MAP) files "do\[\] not actually contain any of the copyrighted art itself," but the court held that "\[t\]he work that Micro Star infringes is the D/N-3D story itself": "the stories told in the N/I MAP files are surely sequels, telling new (though somewhat repetitive) tales of Duke's fabulous adventures. A book about Duke Nukem would infringe for the same reason, even if it contained no pictures." Fair use failed because the use was "purely for financial gain" and the work was not transformative.[^108]

*Posture and limits.* The court reversed the denial of a preliminary injunction and remanded for entry of one; its analysis rested on a presumption of irreparable harm that later Ninth Circuit law has abandoned (the derivative-work reasoning is unaffected).[^109] Footnote 5 limits the holding to files that tell a *Duke Nukem* story: if other files "tell the story of a mousy fellow who travels through a beige maze, killing vicious saltshakers with paper-clips, then the MAP files would not incorporate the protected expression of D/N-3D because they would not be telling a D/N-3D story."[^110] *Micro Star* was also a commercial sale, and FormGen had invited players to make levels while warning them not to sell them.

## 8.3 Look and feel, story and characters

***Tetris v. Xio* (D.N.J. 2012)** found infringement without any code copying: "There is such similarity between the visual expression of Tetris and Mino that it is akin to literal copying."[^111] The same opinion confirms that "\[t\]he game mechanics and the rules are not entitled to protection" (863 F. Supp. 2d at 404), and it found trade-dress infringement as well, a separate risk for projects that imitate a game's look (*id.* at 415-16). A district-court decision, persuasive only. Professor Mark Lemley put the point this way in 2026: "As applied to video games, in which the creative elements predominate, that means that most clones or emulators are copyright infringing even if none of the code is copied directly," while "\[i\]f you produce your own program that has similar functionality to Adobe Acrobat, that's fine, even if you figured it out by reverse engineering their product."[^112] Decompilation is not the problem. Copying the creative layer is.

**What this means for total overhauls.** A new engine that runs the original data the user supplies copies nothing creative. An overhaul with **new quests, characters and stories set in the original game's world, using its established characters and setting,** is likely a derivative work under *Micro Star*'s "sequel" reasoning, even if it ships no original assets. New quests, characters and art are your own expression only if they do not tell the original game**'s story or use its protected characters and world.** Content that is genuinely original (new characters in a new setting) falls on the safe side of footnote 5. Shipping extracted models, textures, voice lines or music copies expression directly. KOTOR II's license also bars "unauthorized levels" as a matter of contract.[^113] In practice, story mods for KOTOR exist because the community has long tolerated them, not because the law clearly permits them.

## 8.4 Secondary liability after *Cox v. Sony* (2026)

Engines and tools are general-purpose, but some users may pirate the game data. *Cox Communications v. Sony Music Entertainment* sharply limited contributory liability: "The provider of a service is contributorily liable for the user's infringement only if it intended that the provided service be used for infringement. The intent required for contributory liability can be shown only if the party induced the infringement or the provided service is tailored to that infringement." A service is "tailored" if it is "not capable of 'substantial' or 'commercially significant' noninfringing uses," and "mere knowledge that a service will be used to infringe is insufficient."[^114] The standard draws on *Sony*'s staple-article rule ("capable of substantial noninfringing uses") and *Grokster*'s inducement rule (distributing a device "with the object of promoting its use to infringe copyright, as shown by clear expression or other affirmative steps taken to foster infringement").[^115] *Grokster* adds that "ordinary acts incident to product distribution, such as offering customers technical support or product updates," do not support liability by themselves (545 U.S. at 937).

*What* Cox *held and did not hold.* Justice Thomas wrote for seven Justices; Justice Sotomayor, joined by Justice Jackson, concurred only in the judgment. **The Court decided only contributory liability.** The Fourth Circuit had reversed the vicarious-liability verdict, and the Supreme Court *denied* Sony's petition on that issue, so *Cox* says nothing about vicarious liability.[^116] *Cox* concerned an internet provider's *service*; applying it to software tools and engines is a strong analogy, not a holding. It does not address direct infringement by developers, § 1201 trafficking, or contract.

Godfrey reached a similar conclusion for *SM64* before *Cox*: because the project did not "tell users where or how to obtain a pirated copy, let alone encourage the practice," contributory liability was unlikely.[^117] Publishers attack bring-your-own-files framing on the facts. Take-Two's December 2026 notices called a "bring your own files" framing "intentionally misleading" where the project allegedly targeted leaked builds.[^118] A news report says Take-Two read one developer's line, "Because I care about me not getting sued, you will need your own copy," as "awareness of Take-Two's rights" \[unverified: from a TorrentFreak report; not found in the posted notices\].[^119] *Practice: make bring-your-own-files real. Have the installer verify a lawful retail or GOG install, read it in place (see* Daybreak*, § 5.5), never link to or hint at pirated sources, never run on leaks, and keep documentation about function, not about avoiding lawsuits.*

## 8.5 Using the game's name: nominative fair use

You may use a trademark to say what your project works with. Under *New Kids on the Block v. News America Publishing*, "the product or service in question must be one not readily identifiable without use of the trademark; second, only so much of the mark or marks may be used as is reasonably necessary to identify the product or service; and third, the user must do nothing that would, in conjunction with the mark, suggest sponsorship or endorsement by the trademark holder." Footnote 7 explains, for example, that a soft-drink competitor may use the mark "Coca-Cola" but not its distinctive lettering.[^120] "An open-source engine compatible with *Star Wars: Knights of the Old Republic II*" in plain text is nominative. A project name built on the mark, the publisher's logo, or box art in your README is not, and box art also raises copyright issues. Add a clear "not affiliated with or endorsed by" notice. *New Kids* binds the Ninth Circuit; other circuits use variants of the test.

**Confidence:** Binding in one circuit (Ninth) for *Galoob* and *Micro Star*; Firm (EU) for *Datel*'s narrow holding; Firm for *Cox* as to services; Argument for tools; Open for vicarious liability.

# 9. Issue VI: Enforcement in Practice

**Bottom line.** No court has held that publishing a decompilation of a lawfully purchased game is either fair use or infringement. Publishers enforce through takedowns. The two publisher lawsuits discussed in this chapter (re3 and Yuzu) ended without a ruling: one by stipulated dismissal, one by consent judgment. The one ruling in the record, *Daybreak* (§ 5.5), granted a preliminary injunction against a server emulator that copied the game's assets. Enforcement concentrates on leaked or unlawfully obtained material, shipped assets and compiled ports, encryption keys, and complete matching decompilations of titles still on sale.

## 9.1 re3/reVC: *Take-Two v. Papenhoff* (N.D. Cal. 2021-2023)

Take-Two sued the re3/reVC developers in September 2021, after they filed DMCA counter-notices. The complaint pleaded two claims: copyright infringement (Claim I, against all defendants) and § 512(f) misrepresentation in the counter-notices (Claim II, against three defendants). It pleaded no § 1201 claim and demanded "maximum statutory damages of \$150,000 for each work infringed" in the alternative.[^121] It quoted the developers' description of their method: "So what we typically do is work with the output of the decompiler and massage it back into readable C++."[^122]

The answer is instructive. The defendants **denied** the paragraph quoting that description (¶ 28), but **admitted**, except as to legal conclusions about the word "derivative," the allegation that combining re3 with the games' assets yields versions "virtually identical to the original Games in function, appearance, and gameplay" (¶ 24). Their First Affirmative Defense pleaded fair use, saying that any copying "was undertaken to allow for interoperability of software and fixing 'bugs'" and that "\[s\]uch actions, comprising reverse engineering, are a transformative use."[^123]

The case ended on April 3, 2023 with a joint stipulation under Rule 41(a)(1)(A)(ii) dismissing "all claims asserted in the above-referenced action against the Named Defendants ... with prejudice," each side bearing its own costs and fees. "The remaining Defendants are not dismissed by this Stipulation."[^124] Any settlement terms are not public \[unverified\]. **No court ruled on fair use or on anything else on the merits.**

**re3 on GitHub today (open item resolved).** As of December 5, 2026, GitHub's API returns "Repository access blocked" for re3 with reason "dmca," a block dated September 30, 2021 (1:33 p.m. EDT), linked to Take-Two's September 29, 2021 "legal action" notice. The reVC repository returns "Not Found."[^125]

## 9.2 Yuzu: *Nintendo v. Tropic Haze* (D.R.I. 2024)

Nintendo's complaint pleaded five counts: trafficking under § 1201(a)(2) and (b)(1), circumvention under § 1201(a)(1), direct infringement (reproduction and distribution), and contributory and inducement liability.[^126] It ended nine days later: on March 6, 2024, Chief Judge McConnell entered a stipulated Final Judgment and Permanent Injunction that included a \$2,400,000 payment.[^127] The stipulated findings rest on trafficking: developing or distributing software that "in its ordinary course functions only when cryptographic keys are integrated without authorization" violates § 1201(a)(2) (Final Judgment ¶ 4). *What it decided:* nothing contested. A consent judgment binds the parties but has no precedential weight. Yuzu is a § 1201 encryption-key case, not a decompilation case.

## 9.3 Nintendo's Rhythm Tengoku notice (Oct. 23, 2026)

This is the clearest decompilation-specific enforcement in the record. Nintendo's notice targeted the *Rhythm Tengoku* decompilation and its forks. It claimed "unauthorized derivative, or decompiled, copies of the video game (i) code, and (ii) audiovisual assets," cited *Micro Star*, stated "\[t\]he entire repository is infringing," and answered **"No"** when asked whether it claimed any technological measure controlling access.[^128] GitHub's API shows the repository blocked since October 23, 2026.[^129] That is how a major publisher frames a published matching decompilation: as reproduction of code and assets, not as a § 1201 issue.

## 9.4 Take-Two's December 2026 notices

Take-Two filed **21 notices** with GitHub: 11 on December 1 and 10 on December 3, 2026. GitHub's processing notes state that each was processed against the entire fork network of the target, from 2 to 3,400 repositories per notice; the stated network sizes total roughly 10,900 repositories.[^130] Twenty of the notices concern projects allegedly built from "leaked console binaries" of *Grand Theft Auto VI*, which third parties allegedly worked "to decompile, translate, and recompile ... into an unauthorized, functioning PC build." One targeted a clone of an arcade game featured within *GTA VI*. GitHub "did not find sufficient information to determine a valid anti-circumvention claim," but found "other valid copyright claim(s)."[^131] The "leaked" premise is Take-Two's allegation. These are leak cases; they say little about lawfully purchased, decades-old games.

## 9.5 What is still up

GitHub API checks on the evening of December 5, 2026 (about 10:56 p.m. EST) showed the *Super Mario 64* decompilation (n64decomp/sm64), the *Ocarina of Time* decompilation (zeldaret/oot) and Ship of Harkinian (HarbourMasters/Shipwright) public and not archived. For KOTOR, seedhartha/reone is public but **archived**, and the modawan/reone fork is public and active.[^132] In 2020, Nintendo targeted the *compiled PC port* of *SM64*, not the decompilation repository.[^133] Godfrey noted that Nintendo had "only sought to remove compiled versions,"[^134] but the 2026 *Rhythm Tengoku* notice shows that this restraint is not a rule. Being public on a given date says nothing about future enforcement.

## 9.6 Your rights when a takedown notice arrives

- **Notice and takedown.** A host like GitHub will disable content on a notice that meets § 512(c)(3). A sender who "knowingly materially misrepresents" that material is infringing is liable for damages, costs and fees under § 512(f).[^135]

- ***Lenz v. Universal* (9th Cir. 2016, amended Mar. 17, 2016; 2-1).** Copyright holders must "consider fair use before sending a takedown notification." The standard is subjective good faith: a holder that forms a good-faith belief, even an unreasonable one, is not liable, though "lip service" to fair use is not enough, and willful blindness can count as knowledge. A plaintiff may recover nominal damages. Judge Milan Smith dissented in part.[^136] Because the notices above recite that the senders considered fair use, § 512(f) claims against publishers are hard to win.

- **Counter-notice.** Under § 512(g), you may counter-notify with a statement "under penalty of perjury" that you have "a good faith belief that the material was removed or disabled as a result of mistake or misidentification." The host must restore the material in "not less than 10, nor more than 14, business days" unless the claimant notifies it that it has sued.[^137]

- **The cost of a counter-notice.** You must give your name, address and phone number and consent to the jurisdiction of a federal district court; if you live outside the U.S., you consent to jurisdiction in "any judicial district in which the service provider may be found."[^138] The re3 developers filed counter-notices and were then sued in California, including on a § 512(f) claim *about their counter-notices*.[^139] Take-Two's complaint pleaded that three developers "submitted to personal jurisdiction" by sending counter-notices (Compl. ¶ 15). No court decided whether they did. **Do not counter-notify without advice from a lawyer.** Counter-notify when you are confident, and be ready to defend.

- **Resilience.** Keep a mirror on a host outside one platform, and keep your provenance records ready to show.

**Confidence:** Firm (§ 512 text); Binding in one circuit (Ninth) for *Lenz*; the enforcement events are facts, not law.

# 10. Issue VII: Outside the United States

**Bottom line.** In the EU and UK, lawful users hold statutory rights to observe, study and test a program, and to decompile it for interoperability, that no contract can remove. Those rights are tied to narrow purposes, and they stop at code "substantially similar in its expression."

## 10.1 The EU Software Directive

Directive 2009/24/EC provides that "\[i\]deas and principles which underlie any element of a computer program, including those which underlie its interfaces, are not protected."[^140] Three provisions matter most:

- **Article 5(3):** a person with a right to use a program may "observe, study or test the functioning of the program in order to determine the ideas and principles which underlie any element of the program" while loading, displaying, running, transmitting or storing it.

- **Article 6(1):** decompilation needs no authorization where it is "indispensable to obtain the information necessary to achieve the interoperability of an independently created computer program with other programs," provided it is done by a licensee or other person with a right to use the copy, the information was not "readily available," and it is "confined to the parts of the original program which are necessary to achieve interoperability."

- **Article 8:** "Any contractual provisions contrary to Article 6 or to the exceptions provided for in Article 5(2) and (3) shall be null and void."[^141]

In the EU, a EULA cannot take these rights away. That is the opposite of *Bowers* and *Davidson*.

## 10.2 The CJEU decisions

- ***SAS Institute v. World Programming* (Grand Chamber 2012).** Functionality, programming languages and data-file formats are not protected program expression (¶¶ 39, 46). Article 5(3) "seeks to ensure that the ideas and principles which underlie any element of a computer program are not protected by the owner of the copyright by means of a licensing agreement" (¶ 51), and the licensee may determine them through acts the license permits (¶¶ 54-59). *Limits:* WPL had not decompiled anything (¶ 44); copying the code implementing a language or format and using it to build similar elements "would be liable to constitute partial reproduction" (¶ 43); and the language and formats might be protected as ordinary works (¶ 45).[^142]

- ***Top System v. Belgian State* (2021).** Article 5(1) entitles "the lawful purchaser of a computer program ... to decompile all or part of that program in order to correct errors affecting its operation," without meeting Article 6's conditions (¶¶ 53, 74). An "error" is "a defect affecting a computer program which is the cause of the malfunctioning of that program" (¶ 59). *Limits:* decompilation is not "necessary" where the source is "lawfully or contractually accessible" (¶ 63); contracts may not abolish the right but may "organise" how it is exercised (¶¶ 66-67); the results may be used only to correct the errors (¶ 69); and reproducing or distributing the decompiled code still requires authorization (¶¶ 70-72).[^143] For modders, *Top System* is the strongest EU authority for decompiling to fix bugs, and the clearest statement that it does not authorize publishing the decompiled code.

- ***Sony v. Datel* (2024).** Runtime variable data is not protected program expression, "in so far as that content does not enable such a program to be reproduced or subsequently created" (§ 8.1).[^144] The judgment adds that competitors "are free, once they establish through independent analysis which ideas, rules or principles are being used, to create their own implementation of them in order to create compatible products," but "may not use the same expression" (¶ 48).

## 10.3 The UK (CDPA 1988)

UK law tracks the Directive. Section 50B permits a lawful user of a program "expressed in a low level language" to decompile it where "it is necessary to decompile the program to obtain the information necessary to create an independent program which can be operated with the program decompiled or with another program," and bars using the information "to create a program which is substantially similar in its expression to the program decompiled." Section 50BA protects observing, studying and testing; section 50A protects necessary back-up copies; and section 296A voids any contract term that prohibits or restricts these acts. Section 50C, by contrast, leaves other "lawful use" copying and adapting subject to the license.[^145] Note that legislation.gov.uk's "/eudr/" pages are a frozen copy of the EU Directive, not current UK law.

## 10.4 The limits, and why they matter for overhauls

Both regimes bar using decompiled information "for the development, production or marketing of a computer program substantially similar in its expression, or for any other act which infringes copyright," and restrict giving it to others except "when necessary for the interoperability of the independently created computer program." Article 6(3) adds the Berne three-step limit: the article may not be applied in a way that "unreasonably prejudices the rightholder's legitimate interests or conflicts with a normal exploitation of the computer program."[^146] So:

- An **engine reimplementation** that interoperates with the original game's data has a credible argument under Article 6 and s. 50B, though no court in the sources has applied them to a replacement game engine (Argument).

- **Bug-fix patches** have *Top System* behind them, if the fix is necessary and the decompiled code is not distributed (Firm for the act; the distribution limit is also Firm).

- A **public matching decompilation** fits poorly. It is "substantially similar in its expression" by design, and publishing it gives information to the world, beyond what interoperability requires.

- **Content overhauls** that reuse the game's expression are outside these exceptions entirely.

## 10.5 Contributor location: EU/UK versus U.S.

A contributor in an EU member state (under its national implementation of the Directive) or the UK who decompiles a lawfully acquired copy for interoperability holds rights the KOTOR II license cannot override, and that license itself carves out what the law "expressly permit\[s\] ... despite a contractual provision to the contrary."[^147] A contributor in Missouri or Minnesota (Eighth Circuit, *Davidson*) or in Massachusetts (First Circuit, where *Bowers* predicted enforceability) faces real contract risk. Which law governs a cross-border project is itself a conflict-of-laws question this guide does not resolve. Projects should let EU and UK contributors do the decompilation-dependent interoperability analysis where possible, and record who did it and where.

**Confidence:** Firm (EU/UK statutory rights and CJEU holdings); Argument (application to replacement game engines).

# 11. Issue VIII: AI-Assisted Decompilation and Reimplementation

**Bottom line.** Using AI tools to analyze a lawfully obtained binary, or to help write original code, is not unlawful in itself. A machine cannot be an author, so code with no human author may have no copyright for an AGPL license to attach to. AI does not launder copying, and whether an AI that has seen decompiled code can be a clean-room implementer is open.

## 11.1 Authorship: *Thaler* and the Copyright Office

The D.C. Circuit held that the Creativity Machine "cannot be the recognized author of a copyrighted work because the Copyright Act of 1976 requires all eligible work to be authored in the first instance by a human being."[^148] *What was held, read narrowly:* the case concerned an application naming the machine as sole author, and the court said the human-authorship requirement "does not prohibit copyrighting work that was made by or with the assistance of artificial intelligence." It did not decide how much human contribution suffices for AI-assisted work; Dr. Thaler had waived the argument that he was the author.[^149] The rule that "purely AI output has no copyright" does not come from ***Thaler*. That phrasing is the Copyright Office's, not the court's.**

The Copyright Office's position: "The use of AI tools to assist rather than stand in for human creativity does not affect the availability of copyright protection for the output." But "\[c\]opyright does not extend to purely AI-generated material," and "prompts do not alone provide sufficient control." Human authors keep rights in their own perceptible expression and in "the creative selection, coordination, or arrangement of material in the outputs, or creative modifications of the outputs."[^150] Agency views are not binding on courts.

## 11.2 Why AGPL projects care

AGPL-3.0 operates through copyright. Code with no human author has no copyright for the license to attach to, so others may be free to take it without honoring the copyleft, including § 13's network-source obligation. *Practice:* have humans review, select, restructure and modify AI output; record that work in commits; require a Developer Certificate of Origin sign-off ("The contribution was created in whole or in part by me and I have the right to submit it under the open source license indicated in the file"); and publish an AI-use policy.[^151]

## 11.3 AI does not launder copying, and it complicates the clean room

AI output that reproduces the game's code is copying, however it was produced. The access-plus-similarity inference (§ 5.2) applies to what the AI was given: an agent fed decompiler output has "access." On clean rooms, the practitioner literature asks the right questions and answers none of them: "Could AI agents be used for both the clean and dirty teams, if given appropriate instructions to partition the clean team from any of the source information?" "If AI ever had access to the source code and then produces a rewrite, is that independent creation or a derivative work?" The same writer recommends that "the process should generate contemporaneous documentation proving independent creation."[^152] **No court has decided whether an AI model that has seen decompiled code can serve as a clean-room implementer.** Until one does, treat an AI that saw the dirty side as dirty.

## 11.4 Training versus analysis

The Copyright Office's training report remains a *pre-publication* version and is not law. It says that "the knowing use of a dataset that consists of pirated or illegally accessed works should weigh against fair use without being determinative," and that whether training is fair "will depend on what works were used, from what source, for what purpose, and with what controls on the outputs."[^153] Feeding your own lawful copy of a binary into an analysis tool is not training a model, and no authority in the sources addresses it. The Office's emphasis on source legitimacy echoes *Atari*'s authorized-copy rule. Feeding leaked builds to an AI is worse, not better.

# 12. Applications: Doctrine Applied to Concrete Scenarios

Each scenario states the facts, applies the doctrine from Chapters 4-11, and gives a confidence label (Firm; Binding in one circuit; Argument; Open; see § 1.3). These are the guide's inferences, not holdings, unless a court decided the same facts. They assume U.S. law unless stated, and a lawfully purchased copy unless stated.

## 12.1 Scenario map

| **\#** | **Scenario**                                                | **Analysis step (fair use)** | **Output (expression)**        | **Contract**                       | **§ 1201**                      | **Overall**                      |
|--------|-------------------------------------------------------------|------------------------------|--------------------------------|------------------------------------|---------------------------------|----------------------------------|
| S1     | GOG copy decompiled to document file formats                | Favorable (9th Cir. binding) | Favorable (formats functional) | Risk if license accepted           | None (DRM-free)                 | Argument, strong                 |
| S2     | Solo developer reads Ghidra output, then writes engine code | Favorable                    | Risk of copying; no wall       | Risk                               | None (GOG)                      | Argument                         |
| S3     | AI agent given decompiler output writes code                | Favorable                    | Same as S2, or worse           | Risk                               | None (GOG)                      | Open                             |
| S4     | Public byte-matching decompilation repository               | Favorable for private work   | High risk                      | Risk                               | Usually none                    | Open; high risk                  |
| S5     | BYO-assets engine reimplementation (reone)                  | Not needed if clean room     | Favorable                      | Low                                | None if reading in place        | Argument, strong                 |
| S6     | Overhaul with new quests in the game's world                | n/a                          | Likely derivative              | License bars "unauthorized levels" | None                            | Binding in one circuit (against) |
| S7     | Steam (DRM) build versus GOG build                          | Same                         | Same                           | Same                               | Steam: real question; GOG: none | Open (Steam)                     |
| S8     | EULA clicked versus never clicked                           | Same                         | Same                           | Clicked: risk; never: none         | Same                            | Open (clicked)                   |
| S9     | EU/UK contributor versus U.S. contributor                   | EU/UK statutory right        | Same limits                    | Void in EU/UK                      | n/a in EU analysis              | Firm (EU/UK)                     |
| S10    | DMCA takedown and counter-notice                            | n/a                          | n/a                            | n/a                                | n/a                             | Firm (procedure)                 |
| S11    | AI-written code in an AGPL project                          | n/a                          | Authorship gap                 | n/a                                | n/a                             | Binding in one circuit; Open     |
| S12    | Runtime bug-fix patcher                                     | Favorable                    | Favorable (*Galoob*)           | Risk                               | Depends on DRM                  | Argument                         |
| S13    | Replacement server for an online game                       | Favorable                    | Risk (assets)                  | High risk                          | High risk                       | Binding/persuasive against       |
| S14    | Project name, logo and box art                              | n/a                          | Box art is expression          | n/a                                | n/a                             | Binding in one circuit           |

## 12.2 S1: Decompiling a GOG copy to document file formats

*Facts.* A modder buys KOTOR on GOG, disassembles swkotor.exe in Ghidra to learn how it parses its archive and model formats, and publishes a written specification of the formats (field names, offsets, meanings) without any code from the game.

*Analysis.* The analysis step fits *Sega* and *Connectix*: an authorized copy, functional elements (file formats), and a legitimate purpose, with intermediate copies only (§§ 4.2-4.4). The published specification describes formats, which are functional; *Altai* filters out elements dictated by compatibility, and in the EU the format of data files is not program expression (CJEU *SAS* ¶ 39) (§ 5.1). There is no DRM on the GOG build, so no § 1201 issue (§ 7.7). The remaining risk is contract: if the modder accepted the KOTOR license, clause (7) forbids discovering "file formats" by reverse engineering (§ 6.4).

*Answer.* Low copyright risk; the main exposure is breach of contract by the person who accepted the license. *Confidence:* **Binding in one circuit** (Ninth) for the analysis step; **Argument** that a format specification is unprotected in the U.S.; **Open** as to the contract.

*Do.* Publish prose specifications, not decompiled code; have the specification written in the project's own words and structure.

## 12.3 S2: A solo developer reads Ghidra output and then writes the engine

*Facts.* One person decompiles the game, reads the pseudo-C, and then writes the engine's equivalent functions.

*Analysis.* The reading is protected as in S1. The problem is the output. Without a wall, the developer has access, so substantial similarity of protected expression will support an inference of copying, and subconscious copying still infringes (*Bright Tunes*/*ABKCO*) (§ 5.2). Copying the original's unnecessary quirks is strong evidence of copying (*Atari*) (§ 5.3). Functional elements and elements dictated by compatibility are filtered out (*Altai*), and in the Ninth Circuit access does not lower the similarity the plaintiff must prove (*Skidmore*).

*Answer.* Lawful if the resulting code expresses the functions in the developer's own way; risky if it tracks the decompiled code's structure, names and sequence. *Confidence:* **Argument.**

*Do.* Write from notes or a specification rather than from the decompiler window; avoid the original's names, ordering and dead code; keep dated notes explaining why compatibility required any close match.

## 12.4 S3: An AI agent is given decompiler output

*Facts.* A project feeds Ghidra output into an AI coding agent and asks it to write a clean reimplementation.

*Analysis.* The agent has "access" in the same sense as S2 (§ 11.3). Nothing makes the agent a clean room, and no court has decided whether it can be one. Output that reproduces protected structure or expression is copying however produced. If the output has little human authorship, the project's AGPL may not attach to it (§§ 11.1-11.2). Using a lawful copy as input avoids the source-legitimacy concern the Copyright Office raises about pirated inputs (§ 11.4).

*Answer.* Treat the agent as on the "dirty" side. *Confidence:* **Open.**

*Do.* Use AI on the specification side (summarizing behavior, drafting format documentation), and use a separate human (or a separately configured agent with no access to decompiled material) to implement from the specification. Log prompts, inputs and human edits.

## 12.5 S4: A public byte-matching decompilation repository

*Facts.* A project publishes C source that compiles to a byte-identical copy of the game's executable; users supply their own copy for assets.

*Analysis.* The private decompiling is fair use under *Sega*/*Connectix* (S1). The published repository is different: it is designed to be substantially similar to the original code, a commentator concedes it is "unambiguously, a derivative work," and no court has ruled on whether publishing one is fair use (§ 5.4; Ch. 2, Rule 3). Under *Warhol*, a use that serves the same purpose as the original (running the game) faces a harder factor-one analysis (§ 4.5). In the EU, *Top System* says reproducing or distributing decompiled code requires authorization, and Article 6 bars a program "substantially similar in its expression" (§§ 10.2, 10.4). Nintendo's 2026 notice treats such a repository as "entirely" infringing (§ 9.3). GitHub has left several such projects up for years (§ 9.5).

*Answer.* The highest-risk output. *Confidence:* **Open** in the U.S. (no merits ruling); **Firm** that EU/UK statutory exceptions do not cover publication.

*Do.* If a community chooses to publish one anyway, never ship assets or binaries, require the user's own copy, avoid titles still on sale, keep the repository non-commercial, and prepare for takedown (§ 9.6).

## 12.6 S5: A bring-your-own-assets engine (reone)

*Facts.* reone describes itself as adhering to "clean-room design principles," relying on "publicly available information (e.g., file format specification provided by BioWare) and our own observations." It ships only its own code and reads the user's installed game data.

*Analysis.* No decompilation is involved, so no fair-use question arises for the analysis step. The engine copies function and formats, which are not protected (*Altai*; CJEU *SAS*) and is the closest analogue to *Google*'s reimplementation (§ 5.1). It incorporates no expression in "concrete or permanent form" (*Galoob*) (§ 8.1). Secondary liability is unlikely after *Cox* because an engine for lawfully installed games has substantial non-infringing uses (§ 8.4). *Daybreak* adds a limit: telling users to copy or modify the game's files can be treated as direct infringement by the project (§ 5.5).

*Answer.* The strongest position in this guide. *Confidence:* **Argument** (strong).

*Do.* Read the user's installed files in place; do not instruct users to copy, move or patch them; verify a lawful install; never ship or link to game assets.

## 12.7 S6: An overhaul with new quests in the game's world

*Facts.* A total-overhaul mod adds new quests, dialogue and companions set in KOTOR's galaxy, using its existing characters and planets, and loads the game's own art.

*Analysis.* Under *Micro Star*, new levels that tell new stories about the original's characters are "sequels" and derivative works even if they contain no art (§ 8.2). Footnote 5 marks the line: a story that is not the original's story, in a world that is not the original's, does not incorporate it. The KOTOR II license separately bars "unauthorized levels" (§ 6.4). Non-commercial distribution helps on fair use, but *Micro Star* rejected fair use for derivative sequels and *Warhol* weighs against uses that share the original's purpose (§ 4.5).

*Answer.* Likely a derivative work. See Rule 9. *Confidence:* **Binding in one circuit** (Ninth) against the overhaul; **Argument** elsewhere.

*Do.* Recognize that community tolerance, not law, is what protects most story mods. Distribute only your own files, non-commercially; avoid the publisher's assets in screenshots and marketing; follow any official modding policy.

## 12.8 S7: Steam (DRM) build versus GOG build

*Facts.* The same project supports both the DRM-free GOG build and the Steam build, which the Deadlystream author says requires patching "at runtime (after steam DRM decrypts everything)."

*Analysis.* On the GOG build there is no access control, so § 1201 is not implicated (§ 7.7). On the Steam build, an access control exists; whether operating on code after the DRM has decrypted it is "circumvention" is undecided. *Corley* holds that authority to view is not authority to decrypt (§ 7.1), and in the Second Circuit fair use is no defense. Section 1201(f) may permit interoperability analysis by a person who lawfully obtained the right to use the program, but courts read it narrowly (§ 7.4).

*Answer.* GOG: no § 1201 issue. Steam: an open question that a project should not build its core workflow around. *Confidence:* **Firm** (GOG); **Open** (Steam runtime patching).

*Do.* Develop against the DRM-free build; never distribute anything that removes or bypasses DRM.

## 12.9 S8: EULA clicked versus never clicked

*Facts.* Contributor A installed the game and accepted its license; contributor B never bought or installed it and works only from A's specifications.

*Analysis.* A is bound by the license and, in jurisdictions that follow *Bowers* and *Davidson*, may face a contract claim for reverse engineering regardless of fair use (§§ 6.1, 6.3). In the Ninth Circuit, A's breach of a covenant is a contract claim, not infringement, unless the term is a condition tied to an exclusive right (*MDY*) (§ 6.2). B is a stranger to the contract (*ProCD*) and faces only copyright claims based on what B copies.

*Answer.* The two-team structure moves contract risk onto the people who study the binary and keeps it off those who write the code. *Confidence:* **Open** (contract override of fair use); **Firm** (contracts bind only parties).

*Do.* Record who accepted which license, and keep the implementers off the decompiler.

## 12.10 S9: EU/UK contributors versus U.S. contributors

*Facts.* One contributor lives in Germany, one in the UK, one in Missouri.

*Analysis.* The German and UK contributors may decompile a lawfully acquired copy where indispensable for interoperability of an independently created program, and to correct errors (*Top System*); contrary license terms are void (Art. 8; CDPA s. 296A) (§§ 10.1-10.3). They may not use the information for a program substantially similar in expression or share it beyond interoperability needs (§ 10.4). The Missouri contributor is in the Eighth Circuit, where *Davidson* enforced anti-reverse-engineering terms on its narrow facts (§ 6.1).

*Answer.* EU/UK contributors hold firmer rights for the analysis step; nobody's rights cover publishing decompiled code. *Confidence:* **Firm** (EU/UK rights); **Open** (which law governs a cross-border project).

*Do.* Assign decompilation-dependent interoperability analysis to EU/UK contributors where possible, and record it.

## 12.11 S10: A DMCA takedown arrives

*Facts.* GitHub disables a project's repository on a publisher's notice.

*Analysis.* The sender must have considered fair use (*Lenz*), but the standard is subjective good faith (§ 9.6). A counter-notice under § 512(g) restores the material in 10-14 business days unless the sender sues, but it requires the contributor's identity and consent to U.S. jurisdiction; the re3 developers were sued after counter-noticing, including on a § 512(f) claim about their counter-notices (§ 9.1).

*Answer.* A counter-notice is a right, with real costs. *Confidence:* **Firm** (procedure); **Binding in one circuit** (*Lenz*).

*Do.* Get a lawyer before counter-noticing; preserve provenance records; maintain a mirror; do not repost the removed material elsewhere while the dispute is live.

## 12.12 S11: AI-written code in an AGPL project

*Facts.* Half of a module's code was generated by an AI assistant from a human-written specification and lightly edited.

*Analysis.* Under *Thaler*, a machine cannot be the author; the human contributor owns only his or her own expression and creative selection, arrangement or modification (§ 11.1). To the extent the module has no human author, the AGPL has nothing to attach to, and a third party could use that portion without honoring the copyleft (§ 11.2). If the AI was given decompiled code, S3's copying risk also applies.

*Answer.* The project's license may not reach purely AI-generated portions. *Confidence:* **Binding in one circuit** (D.C.) on machine authorship; **Open** on how much human contribution suffices.

*Do.* Require meaningful human review and modification, record it in commit history, require DCO sign-off, and adopt a written AI-use policy.

## 12.13 S12: A runtime bug-fix patcher

*Facts.* A tool patches the game in memory at launch to fix crashes and add features, shipping only its own code and a table of addresses.

*Analysis.* Runtime modification that does not incorporate the game's expression in concrete or permanent form is not a derivative work in the Ninth Circuit (*Galoob*), and runtime variable data is not program expression in the EU (*Datel*) (§ 8.1). In the EU, decompiling to correct errors is protected (*Top System*), but distributing decompiled code is not (§ 10.2). The address table is functional data. On DRM builds, § 1201 questions arise (S7).

*Answer.* Favorable on a DRM-free build. *Confidence:* **Binding in one circuit** (*Galoob*); **Firm** (EU, error correction); **Argument** (address tables).

*Do.* Ship only the patcher's own code; target the DRM-free build; avoid embedding decompiled functions.

## 12.14 S13: A replacement server for an online game

*Facts.* A project builds a server emulator so that players can keep playing an online game.

*Analysis.* Both server-emulator cases went against the emulator: *Davidson* (clicked terms; unauthorized copies; § 1201(f) unavailable) and *Daybreak* (copied assets; client modification; login bypass likely circumvention) (§§ 7.6, 5.5). The 2024 exemption covers restoring local play after authentication servers shut down, not online play; proposed Class 10 would address replacement network infrastructure but has not been adopted (§ 7.5).

*Answer.* High risk while the game is still operated. *Confidence:* **Binding in one circuit** (Eighth, *Davidson*) and persuasive district-court authority (*Daybreak*) against.

*Do.* Get counsel; do not redirect or spoof authentication; follow the Class 10 proceeding.

## 12.15 S14: Project name, logo and box art

*Facts.* A project calls itself "KOTOR Reborn," uses the *Star Wars* logo, and shows box art in its README.

*Analysis.* Plain-text nominative use to say what the project works with is permitted under *New Kids*, but only so much of the mark as is reasonably necessary, and nothing that suggests sponsorship (§ 8.5). A name built on the mark and the stylized logo go beyond that. Box art is copyrighted expression (the *Micro Star* screen-shot injunction was affirmed) (§ 8.2).

*Answer.* Rename and use plain text. *Confidence:* **Binding in one circuit** (Ninth).

*Do.* Use a distinct project name, plain-text compatibility statements, and a "not affiliated with or endorsed by" notice.

# 13. Ethics: Earning the Rights You Claim

A rights-forward community should also be a credible one. Courts, platforms and publishers judge projects by their conduct, and so does the public whose support makes reform possible.

**1. Use the "clean room" label honestly, and back it with records.** "Clean room" is a factual claim about process. reone states that it "adheres to clean-room design principles" and does "not condone the use of decompilation." That is a strong position *if it is true*; it is the project's self-description, not an audited finding. If your project decompiles, say so and explain your safeguards; do not call it a clean room. A false label is worse than none. A fact-finder will test it, it undermines every other assertion you make, and a counter-notice is made "under penalty of perjury," with § 512(f) liability for knowing misrepresentations running both ways.[^154] A real clean room produces records: who saw what, when, and what crossed the wall (specifications only).

**2. Preservation is a value, but whether the game is on sale matters.** KOTOR II is sold today on GOG.[^155] The preservation exemption does not apply to games "reasonably available in the commercial marketplace," and the fourth fair-use factor weighs market harm.[^156] Godfrey's market-harm argument for *SM64* rests on the project requiring a copy of the game.[^157] The ethical position and the legally strongest position are the same: build things that *require* a lawful copy and add value to it (new platforms, fixes, accessibility, mod tooling), and never build a substitute for buying the game.

**3. No leaks, ever.** Leaked source, builds and development kits poison provenance and defeat the authorized-copy condition (§ 4.4). The Take-Two GTA VI notices show how a leak-based project is treated, and how its bring-your-own-files framing is turned against it.[^158] Refuse leaked material, purge it from history if it ever lands, and say so publicly.

**4. Respect the people whose work you build on.** Credit the original developers. Respect publishers' trademarks and the original creators' stories and characters, which is also where the law is least forgiving (§ 8.3). Respect your own maintainers' decisions, including the decision to archive a project, as reone's founder did when development moved to a fork.

**5. Be honest about what this guide is.** This is research by a law student, not legal advice. Overclaiming ("decompilation is legal, period") gets people sued. Accurate claims ("analysis of a lawful copy is fair use in the Ninth Circuit; here is how we stay inside that") protect them.

# 14. Practices Checklist

**Your core rights.** In the U.S.: to study a lawfully obtained game, including by disassembly, to reach its functional elements (*Sega*; *Connectix*; binding in the Ninth Circuit, persuasive elsewhere); to write independent code that uses unprotected ideas, functions and file formats (§ 102(b); *Altai*; *Google* by analogy); to modify the game as it runs on your own machine (*Galoob*; Ninth Circuit); to name the game you are compatible with (*New Kids*); to distribute general-purpose tools without contributory liability based on mere knowledge of misuse (*Cox*, by analogy from services); and to counter-notify against a mistaken takedown (§ 512(g)). **EU/UK contributors** also have non-waivable rights to observe, study and test, to decompile for interoperability, and (in the EU) to decompile to correct errors (Directive arts. 5(1), 5(3), 6, 8; *Top System*; CDPA ss. 50B, 50BA, 296A).

**Before you start**

- [ ] **Buy a lawful copy, preferably DRM-free (GOG where available).** Keep the receipt and record the build hash and storefront. An authorized copy is the premise of *Sega* and *Connectix*, the stated condition in *Atari*, and a requirement of § 1201(f) and the EU exceptions.

- [ ] **Save the license.** Archive the EULA, store terms and in-game license text for each version you touch, with dates (KOTOR II manual; GOG; Steam § 2.G).

- [ ] **Record who accepted which license.** People who studied the binary under a no-reverse-engineering clause carry contract risk; implementers who never accepted it do not (§ 6.3).

- [ ] **Note contributor location.** EU/UK contributors have statutory interoperability rights; U.S. contributors in *Davidson* and *Bowers* jurisdictions face contract risk.

- [ ] **Ban leaked builds and leaked source.** Adopt a contribution rule and a purge procedure.

**While you work**

- [ ] **Document provenance.** Keep dated notes of what was learned, from what source (public documents, black-box observation, disassembly), and why disassembly was necessary.

- [ ] **Use a two-team or documented clean-room process.** Analysts write plain-language specifications. Implementers write code from the specifications only. Keep decompiler output out of the implementation repository.

- [ ] **Do not copy unnecessary details.** No original names, comments or dead code, and no ordering quirks unless compatibility requires them, with a written note when it does (*Atari*).

- [ ] **Leave DRM alone.** Do not circumvent access controls, do not redirect or spoof authentication (*Daybreak*), and do not build workflows that depend on DRM-decrypted memory. Never publish keys or stripping tools.

- [ ] **Log AI use.** Record the tool and model, prompts, inputs (never leaked material), outputs used, and human edits. Treat any AI that saw decompiled code as being on the "dirty" side.

**What you ship**

- [ ] **Never ship game assets; users supply their own files, read in place.** Distribute only your code and your own original content. The installer or engine reads the user's own install where it is, ideally verifying a retail or GOG copy, and never tells users to copy, move or modify the game's files (*Daybreak*).

- [ ] **No full decompiled source of a title still on sale** unless the community knowingly accepts *Rhythm Tengoku*-style takedown risk.

- [ ] **No retold story, no new adventures for the original's characters in its world, and no recreated look and feel** without permission (*Micro Star*; *Tetris*). Genuinely new stories, characters and art.

- [ ] **Stay non-commercial.** Donations counted as revenue in *Daybreak*, and *Micro Star* rejected fair use for a commercial sale. Non-commercial status helps a fair-use defense. It does not excuse a license breach or circumvention (*Davidson*).

- [ ] **Do not rely on a publisher's tolerance.** Tolerating other fan projects gave no defense in *Daybreak*, and FormGen's invitation to make free levels did not license their sale in *Micro Star*.

- [ ] **Name things nominatively.** Plain-text compatibility statements, no logos or box art, and a non-affiliation notice (*New Kids*).

- [ ] **License your own code under AGPL-3.0, with a DCO.** You cannot license the publisher's material. Require a Developer Certificate of Origin sign-off on every commit, plus a project attestation that the contributor wrote the code, worked from a lawful copy, used no leaked material, is under no conflicting NDA, and disclosed AI assistance. Require human review and modification of AI output.

- [ ] **Write a truthful LEGAL.md.** Describe your actual process, modeled on reone's structure but not its words unless they are true for you.

**If a notice comes**

- [ ] **Read the notice closely.** Is it about assets, code, a § 1201 claim, or a license? Preserve everything; do not delete history in a panic.

- [ ] **Get a lawyer before counter-notifying.** A counter-notice means sworn statements, disclosure of your identity and consent to U.S. federal jurisdiction (§ 512(g)(3)). EFF's Coders' Rights Project can help find counsel.

- [ ] **Keep a mirror** and your provenance file ready.

- [ ] **Speak up in rulemaking.** First-round comments in the 2027 § 1201 proceeding are due December 7, 2026; later rounds and future cycles are the place to ask for a modding and interoperability exemption.

**Closing.** The law gives open-source modding communities more room than the takedown headlines suggest. Studying a game you own, down to its machine code, has the strongest appellate support of any step in the process. Writing your own engine that speaks the game's formats has Supreme Court-level support by analogy in *Google v. Oracle*. General-purpose, bring-your-own-files tools gained protection by analogy in *Cox*. In Europe and the UK, a license cannot take the core interoperability rights away. The risks are real but specific: contracts in some U.S. circuits, DRM and authentication, shipping or retelling the game's creative expression, and tainted copies. Each one can be engineered around with lawful copies, process discipline, AI logs, asset-free distribution and honest labeling. Communities that adopt those practices are exercising their rights, not just avoiding risk, and they are building the record that future courts and rulemakers will look at.

# 15. Holdings Table

For each authority: the posture, the narrowest actual holding, the dicta or limits that matter, how this guide uses it, and a confidence grade for that use. "PI" means preliminary injunction; "SJ" means summary judgment.

| **Case**                                                             | **Posture**                                                                                | **Actual holding**                                                                                                                                           | **Dicta / limits**                                                                                                                              | **Guide's use**              | **Confidence**                                        |
|----------------------------------------------------------------------|--------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------|-------------------------------------------------------|
| *Sega v. Accolade* (9th Cir. 1992)                                   | Appeal from PI; reversed                                                                   | Disassembly is fair use where it is the only way to reach functional elements and the reason is legitimate (1527-28)                                         | Analysis step only; finished products not insulated (1528); disassembly not always the only means (n.8); rejected requiring a clean room (1526) | Rule 1; Ch. 4                | Binding in one circuit (9th)                          |
| *Sony v. Connectix* (9th Cir. 2000)                                  | Appeal from PI; reversed, PI dissolved                                                     | Intermediate copying of BIOS to reach unprotected elements was fair use (602, 608)                                                                           | Final emulator contained no Sony code; "modestly transformative" (606)                                                                          | Rule 1; Ch. 4; S5            | Binding in one circuit (9th)                          |
| *Atari v. Nintendo* (Fed. Cir. 1992)                                 | Appeal from PI; affirmed (against reverse engineer)                                        | Reverse engineering "untainted by the purloined copy" is fair use; fair use requires "an authorized copy" (843); copying beyond necessity infringes (844)    | Applied 9th Cir. law; Atari lost on misappropriated copy and unnecessary instructions (845); *Bateman* doubted its precedential value           | Rules 2, 3, 5; §§ 4.4, 5.3   | Argument (persuasive only)                            |
| *Bateman v. Mnemonics* (11th Cir. 1996)                              | Appeal from jury verdict; reversed for instruction error                                   | Jury must be allowed to filter unprotected elements; compatibility "may negate" infringement (1547)                                                          | *Sega* "persuasive" only in n.18 dicta (1539 n.18); interfaces *not* uncopyrightable as a matter of law (1547)                                  | Rules 1, 4; § 5.1            | Binding in one circuit (11th)                         |
| *Google v. Oracle* (U.S. 2021)                                       | Review of Fed. Cir. reversal of jury verdict; reversed                                     | Reimplementing declaring code was fair use as a matter of law (slip 35)                                                                                      | Copyrightability only *assumed* (slip 15); *Sega*/*Connectix* only in citation parentheticals (slip 17)                                         | Rules 1, 4; §§ 4.3, 5.1      | Firm (for its facts); Argument (by analogy)           |
| *Warhol v. Goldsmith* (U.S. 2023)                                    | Review of 2d Cir. reversal of SJ (factor one only); affirmed                               | Factor one asks whether the use has a different purpose; same-purpose commercial uses weigh against fair use (slip 16, 19)                                   | Limited to the licensing use at issue; discussed *Google* in n.8; did not address reverse engineering                                           | § 4.5                        | Firm (standard); Argument (effect on *Connectix*)     |
| *Computer Assocs. v. Altai* (2d Cir. 1992)                           | Appeal from bench judgment; affirmed in part, vacated in part                              | AFC test; rewritten OSCAR 3.5 not substantially similar (706-12)                                                                                             | Never says "clean room"; rewrite was post-suit remediation; trade-secret preemption vacated on rehearing; Altimari, J., partial dissent (721)   | Rules 4, 5; §§ 5.1-5.2       | Binding in one circuit (2d)                           |
| *Lotus v. Borland* (1st Cir. 1995)                                   | Appeal from judgment; reversed                                                             | Menu command hierarchy is an uncopyrightable method of operation (815)                                                                                       | Aff'd 4-4 (Stevens, J., not participating): no national precedent                                                                               | Rule 4; § 5.1                | Binding in one circuit (1st)                          |
| *SAS v. World Programming* (Fed. Cir. 2023)                          | Appeal from E.D. Tex. dismissal after copyrightability hearing; affirmed                   | SAS failed to carry its burden to show protectable expression after filtration (slip 24)                                                                     | Burden/proof holding under 5th Cir. law; Newman, J., dissenting; not a ruling that SAS's elements are unprotectable as a matter of law          | Rule 4; § 5.1                | Argument (persuasive only)                            |
| *Skidmore v. Led Zeppelin* (9th Cir. 2020) (en banc)                 | Appeal from jury verdict; affirmed                                                         | Inverse-ratio rule abrogated; access "in no way can prove substantial similarity" (slip 7, 32)                                                               | Music case; does not address subconscious copying                                                                                               | Rule 5; § 5.2                | Binding in one circuit (9th)                          |
| *Bright Tunes v. Harrisongs* (S.D.N.Y. 1976); *ABKCO* (2d Cir. 1983) | Bench trial; liability affirmed on appeal from later judgment                              | Subconscious copying infringes (180-81); copying inferred from access plus similarity (997-99)                                                               | Music case                                                                                                                                      | Rule 5; § 5.2                | Binding in one circuit (2d) via *ABKCO*               |
| *NEC v. Intel* (N.D. Cal. 1989)                                      | Bench trial                                                                                | Intel forfeited copyright by distributing without notice; clean-room microcode was evidence that similarities came from constraints                          | Full text not obtained \[unverified\]; evidentiary point only                                                                                   | Rule 5; § 5.2                | Argument                                              |
| *Bowers v. Baystate* (Fed. Cir. 2003)                                | Appeal from jury verdict; 2-1 on preemption                                                | Shrinkwrap no-reverse-engineering term not preempted, predicting 1st Cir. law (1323-26)                                                                      | Dyk, J., dissenting (1335-38), but would allow freely negotiated waivers (1336-37)                                                              | Rule 6; § 6.1                | Argument (persuasive only)                            |
| *Davidson v. Jung* (8th Cir. 2005)                                   | Appeal from SJ; affirmed                                                                   | On appellants' concessions, contract terms did not conflict with § 1201(f); § 1201(f) unavailable where circumvention enabled infringement (638 n.9, 639-42) | Fair use and express preemption conceded away; not a fair-use-waiver holding                                                                    | Rules 6, 8; §§ 6.1, 7.4, 7.6 | Binding in one circuit (8th), narrowly                |
| *ProCD v. Zeidenberg* (7th Cir. 1996)                                | Appeal from judgment; reversed                                                             | Shrinkwrap license enforceable; two-party contracts generally not "equivalent" rights under § 301 (1454)                                                     | Disassembly remark is dicta; refused a per se rule (1455); no fair use                                                                          | Rule 6; § 6.1                | Binding in one circuit (7th)                          |
| *Vault v. Quaid* (5th Cir. 1988)                                     | Appeal from judgment; affirmed                                                             | "At least this provision" of Louisiana's License Act preempted as conflicting with § 117 (270)                                                               | State statute, not private contract; owner under § 117; pre-DMCA                                                                                | Rule 6; § 6.2                | Binding in one circuit (5th), narrowly                |
| *MDY v. Blizzard* (9th Cir. 2010)                                    | Appeal from SJ and bench rulings; affirmed in part, reversed in part, vacated and remanded | Covenant vs. condition (939-41); no infringement nexus under § 1201(a) (950, 952); Warden effective as to dynamic non-literal elements (952-54)              | Fair use as § 1201 defense left open (n.12); § 1201(f) not reached (n.19)                                                                       | Rules 6, 7; §§ 6.2, 7.2-7.3  | Binding in one circuit (9th)                          |
| *Vernor v. Autodesk* (9th Cir. 2010)                                 | Appeal from SJ; vacated and remanded                                                       | Three-factor licensee test (1110-11)                                                                                                                         | Software licenses with transfer and use restrictions make users licensees                                                                       | § 4.6                        | Binding in one circuit (9th)                          |
| *Universal v. Corley* (2d Cir. 2001)                                 | Appeal from permanent injunction; affirmed                                                 | § 1201 targets circumvention, not later use; fair use no defense to trafficking claims (443); authority to view is not authority to decrypt (444)            | DVD/DeCSS facts                                                                                                                                 | Rule 7; § 7.1                | Binding in one circuit (2d)                           |
| *Universal v. Reimerdes* (S.D.N.Y. 2000)                             | Bench trial; permanent injunction                                                          | § 1201(f) did not cover public dissemination of DeCSS (320); weak ciphers still "effective" (317-18)                                                         | District court                                                                                                                                  | Rule 8; § 7.4                | Argument                                              |
| *Green v. DOJ* (D.C. Cir. 2024)                                      | Appeal from final judgment after dismissal of facial claims; affirmed                      | Facial First Amendment challenges to § 1201 rejected                                                                                                         | Describes fair use as no defense (slip 16) in passing; as-applied claims dismissed; notes no other circuit adopted *Chamberlain* (n.1)          | § 7.1                        | Binding in one circuit (D.C.) on First Amendment only |
| *Chamberlain v. Skylink* (Fed. Cir. 2004)                            | Appeal from SJ; affirmed                                                                   | § 1201 requires a nexus to copyright-protected interests (1202)                                                                                              | Fair use left open (n.14); § 1201(f) not reached (n.15); contract-prohibited uses reserved (n.17); rejected by *MDY*                            | Rule 7; § 7.2                | Argument (persuasive only)                            |
| *Lexmark v. Static Control* (6th Cir. 2004)                          | Appeal from PI; vacated                                                                    | Authentication did not "effectively control access" where the program could be read directly (546-47)                                                        | Weak locks can count (549); two planes (548); § 1201(f) possibly available in PI context (550-51); Feikens, J., partly dissenting               | Rule 8; §§ 7.3-7.4           | Binding in one circuit (6th)                          |
| *Galoob v. Nintendo* (9th Cir. 1992)                                 | Appeal from bench judgment; affirmed                                                       | Game Genie displays were not derivative works; derivative works must incorporate a work in "concrete or permanent form" (967-69)                             | Rymer, J., concurred only in judgment (972); fair-use discussion "clearly dicta" per *Micro Star* (1113)                                        | Rule 9; § 8.1; S12           | Binding in one circuit (9th)                          |
| *Micro Star v. FormGen* (9th Cir. 1998)                              | Appeal from partial PI rulings; reversed in part, affirmed in part                         | User-made levels telling Duke Nukem stories were derivative "sequels"; fair use rejected (1110-13)                                                           | Commercial; n.5 (non-Duke stories not derivative); irreparable-harm presumption since abrogated                                                 | Rule 9; § 8.2; S6            | Binding in one circuit (9th)                          |
| *Tetris v. Xio* (D.N.J. 2012)                                        | SJ for plaintiff                                                                           | Copying look and feel of game infringed without code copying (410)                                                                                           | District court                                                                                                                                  | Rule 9; § 8.3                | Argument                                              |
| *Sony v. Universal* (U.S. 1984)                                      | Review of judgment                                                                         | Staple-article rule: no contributory liability for products capable of substantial non-infringing uses (442)                                                 | Pre-DMCA; later negative treatment concerns statutory supersession only                                                                         | Rule 10; § 8.4               | Firm                                                  |
| *MGM v. Grokster* (U.S. 2005)                                        | Review of SJ                                                                               | Inducement liability for distributing a device with the object of promoting infringement (936-37)                                                            |                                                                                                                                                 | Rule 10; § 8.4               | Firm                                                  |
| *Cox v. Sony* (U.S. 2026)                                            | Review of jury verdict; reversed                                                           | Contributory liability for a service requires inducement or a service tailored to infringement; knowledge insufficient (slip 7-8)                            | Contributory only; cert. on vicarious liability denied (slip 6); Sotomayor and Jackson, JJ., concurred in judgment; service, not software       | Rule 10; § 8.4               | Firm (services); Argument (tools)                     |
| *New Kids v. News America* (9th Cir. 1992)                           | Appeal from SJ; affirmed                                                                   | Three-part nominative fair use test (308 & n.7)                                                                                                              | Trademark only                                                                                                                                  | § 8.5; S14                   | Binding in one circuit (9th)                          |
| *Lenz v. Universal* (9th Cir. 2016)                                  | Interlocutory appeal from SJ denials; affirmed                                             | Senders must consider fair use; subjective good faith; nominal damages available (1148, 1153-54, 1156)                                                       | Amended Mar. 17, 2016; 2-1 (M. Smith, J., partly dissenting)                                                                                    | Rule 11; § 9.6               | Binding in one circuit (9th)                          |
| *Thaler v. Perlmutter* (D.C. Cir. 2025)                              | Appeal from SJ (APA review); affirmed                                                      | Copyright Act requires human authorship; a machine cannot be the author (slip 3)                                                                             | Does not bar AI-assisted works (slip 18); line-drawing left open; authorship-by-Thaler argument waived (slip 23)                                | Rule 13; § 11.1              | Binding in one circuit (D.C.)                         |
| *Daybreak v. Takahashi* (S.D. Cal. 2025)                             | PI granted Sept. 19, 2025; \$1M bond                                                       | Likely direct infringement (assets; BYO copy instruction), likely § 1201(a)(1)-(2) violation, fair use likely fails (slip 9-25)                              | District-court PI; likelihood only; later history not reviewed \[unverified\]                                                                   | Rule 3; §§ 5.5, 7.3, 7.6     | Argument                                              |
| *SAS v. WPL* (CJEU 2012)                                             | Preliminary reference                                                                      | Functionality, programming language and data-file formats not program expression (¶¶ 39, 46); Art. 5(3) rights cannot be contracted away (¶¶ 50-62)          | Copying implementing code may be partial reproduction (¶ 43); no decompilation in the case (¶ 44); InfoSoc protection possible (¶ 45)           | Rules 4, 12; §§ 5.1, 10.2    | Firm (EU)                                             |
| *Top System* (CJEU 2021)                                             | Preliminary reference                                                                      | Lawful purchaser may decompile to correct errors without Art. 6 conditions, only as necessary (¶¶ 53, 74)                                                    | No use beyond correction; reproduction or distribution of decompiled code needs authorization (¶¶ 69-72)                                        | Rule 12; § 10.2; S12         | Firm (EU)                                             |
| *Sony v. Datel* (CJEU 2024)                                          | Preliminary reference                                                                      | Runtime variable data not protected under the Software Directive, insofar as it does not enable reproduction (¶ 52)                                          | InfoSoc/audiovisual question not addressed (¶ 29)                                                                                               | §§ 8.1, 10.2                 | Firm (EU)                                             |
| *Take-Two v. Papenhoff* (N.D. Cal.)                                  | Stipulated dismissal, Apr. 3, 2023                                                         | None (no adjudication)                                                                                                                                       | Named defendants dismissed with prejudice; Does not dismissed; terms not public                                                                 | § 9.1                        | n/a (fact)                                            |
| *Nintendo v. Tropic Haze* (D.R.I.)                                   | Consent judgment, Mar. 6, 2024                                                             | None contested; \$2.4M and injunction by consent                                                                                                             | Five counts (three § 1201, two copyright); no precedent                                                                                         | § 9.2                        | n/a (fact)                                            |

# 16. Table of Authorities

## Cases (United States)

| **Authority**                                                                                                                            | **Court / binding scope**                       | **Chapters**   |
|------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------|----------------|
| *ABKCO Music, Inc. v. Harrisongs Music, Ltd.*, 722 F.2d 988 (2d Cir. 1983)                                                               | 2d Cir.                                         | 3, 5           |
| *Andy Warhol Found. for the Visual Arts, Inc. v. Goldsmith*, 598 U.S. 508 (2023)                                                         | U.S. (all courts)                               | 2, 3, 4        |
| *Atari Games Corp. v. Nintendo of Am. Inc.*, 975 F.2d 832 (Fed. Cir. 1992)                                                               | Fed. Cir. (applying 9th Cir. law); persuasive   | 2, 4, 5        |
| *Bateman v. Mnemonics, Inc.*, 79 F.3d 1532 (11th Cir. 1996)                                                                              | 11th Cir.                                       | 2, 4, 5        |
| *Bowers v. Baystate Techs., Inc.*, 320 F.3d 1317 (Fed. Cir. 2003)                                                                        | Fed. Cir. (predicting 1st Cir. law); persuasive | 2, 6           |
| *Bright Tunes Music Corp. v. Harrisongs Music, Ltd.*, 420 F. Supp. 177 (S.D.N.Y. 1976)                                                   | S.D.N.Y.; affirmed on liability in *ABKCO*      | 2, 3, 5        |
| *Chamberlain Grp., Inc. v. Skylink Techs., Inc.*, 381 F.3d 1178 (Fed. Cir. 2004)                                                         | Fed. Cir.; rejected in 9th Cir.                 | 2, 3, 7        |
| *Computer Assocs. Int'l, Inc. v. Altai, Inc.*, 982 F.2d 693 (2d Cir. 1992)                                                               | 2d Cir.                                         | 2, 3, 5        |
| *Cox Commc'ns, Inc. v. Sony Music Ent.*, 607 U.S. 583 (2026)                                                                             | U.S. (all courts)                               | 2, 3, 8        |
| *Davidson & Assocs. v. Jung*, 422 F.3d 630 (8th Cir. 2005)                                                                               | 8th Cir.                                        | 2, 6, 7        |
| *Daybreak Game Co. v. Takahashi*, No. 3:25-cv-01489-BAS-BLM, 2025 U.S. Dist. LEXIS 184722 (S.D. Cal. Sept. 19, 2025) (order granting PI) | S.D. Cal.; persuasive                           | 2, 3, 5, 7, 12 |
| *Google LLC v. Oracle Am., Inc.*, 593 U.S. 1 (2021)                                                                                      | U.S. (all courts)                               | 2, 3, 4, 5     |
| *Green v. U.S. Dep't of Justice*, 111 F.4th 81 (D.C. Cir. 2024)                                                                          | D.C. Cir.                                       | 2, 7           |
| *Lenz v. Universal Music Corp.*, 815 F.3d 1145 (9th Cir. 2016)                                                                           | 9th Cir.                                        | 2, 9           |
| *Lewis Galoob Toys, Inc. v. Nintendo of Am., Inc.*, 964 F.2d 965 (9th Cir. 1992)                                                         | 9th Cir.                                        | 2, 3, 8        |
| *Lexmark Int'l, Inc. v. Static Control Components, Inc.*, 387 F.3d 522 (6th Cir. 2004)                                                   | 6th Cir.                                        | 2, 3, 7        |
| *Lotus Dev. Corp. v. Borland Int'l, Inc.*, 49 F.3d 807 (1st Cir. 1995), *aff'd by an equally divided Court*, 516 U.S. 233 (1996)         | 1st Cir.                                        | 2, 3, 5        |
| *MDY Indus., LLC v. Blizzard Ent., Inc.*, 629 F.3d 928 (9th Cir. 2010), *as amended on denial of reh'g* (Feb. 17, 2011)                  | 9th Cir.                                        | 2, 3, 6, 7     |
| *Metro-Goldwyn-Mayer Studios Inc. v. Grokster, Ltd.*, 545 U.S. 913 (2005)                                                                | U.S. (all courts)                               | 2, 3, 8        |
| *Micro Star v. FormGen Inc.*, 154 F.3d 1107 (9th Cir. 1998)                                                                              | 9th Cir.                                        | 2, 3, 8        |
| *NEC Corp. v. Intel Corp.*, No. C-84-20799, 1989 U.S. Dist. LEXIS 1409, 10 U.S.P.Q.2d 1177 (N.D. Cal. Feb. 6, 1989)                      | N.D. Cal.; persuasive; full text not obtained   | 2, 5           |
| *New Kids on the Block v. News Am. Publ'g, Inc.*, 971 F.2d 302 (9th Cir. 1992)                                                           | 9th Cir.                                        | 3, 8           |
| *Nintendo of Am. Inc. v. Tropic Haze LLC*, No. 1:24-cv-00082-JJM-LDA (D.R.I. Mar. 6, 2024) (consent judgment)                            | No precedent                                    | 2, 3, 9        |
| *ProCD, Inc. v. Zeidenberg*, 86 F.3d 1447 (7th Cir. 1996)                                                                                | 7th Cir.                                        | 2, 3, 6        |
| *SAS Inst., Inc. v. World Programming Ltd.*, 64 F.4th 1319 (Fed. Cir. 2023)                                                              | Fed. Cir. (applying 5th Cir. law); persuasive   | 2, 5, 6        |
| *Sega Enters. Ltd. v. Accolade, Inc.*, 977 F.2d 1510 (9th Cir. 1992), *as amended* (Jan. 6, 1993)                                        | 9th Cir.                                        | 2, 3, 4, 5     |
| *Skidmore v. Led Zeppelin*, 952 F.3d 1051 (9th Cir. 2020) (en banc)                                                                      | 9th Cir.                                        | 2, 3, 5        |
| *Sony Comput. Ent., Inc. v. Connectix Corp.*, 203 F.3d 596 (9th Cir. 2000)                                                               | 9th Cir.                                        | 2, 3, 4        |
| *Sony Corp. of Am. v. Universal City Studios, Inc.*, 464 U.S. 417 (1984)                                                                 | U.S. (all courts)                               | 2, 3, 8        |
| *Take-Two Interactive Software, Inc. v. Papenhoff*, No. 3:21-cv-06831-TSH (N.D. Cal. Apr. 3, 2023) (stipulated dismissal)                | No precedent                                    | 2, 3, 6, 9     |
| *Tetris Holding, LLC v. Xio Interactive, Inc.*, 863 F. Supp. 2d 394 (D.N.J. 2012)                                                        | D.N.J.; persuasive                              | 2, 8           |
| *Thaler v. Perlmutter*, 130 F.4th 1039 (D.C. Cir. 2025), *cert. denied*, No. 25-449 (U.S. Mar. 2, 2026)                                  | D.C. Cir.                                       | 2, 3, 11       |
| *Universal City Studios, Inc. v. Corley*, 273 F.3d 429 (2d Cir. 2001)                                                                    | 2d Cir.                                         | 2, 7           |
| *Universal City Studios, Inc. v. Reimerdes*, 111 F. Supp. 2d 294 (S.D.N.Y. 2000)                                                         | S.D.N.Y.; persuasive                            | 2, 3, 7        |
| *Vault Corp. v. Quaid Software Ltd.*, 847 F.2d 255 (5th Cir. 1988)                                                                       | 5th Cir.                                        | 2, 3, 6        |
| *Vernor v. Autodesk, Inc.*, 621 F.3d 1102 (9th Cir. 2010)                                                                                | 9th Cir.                                        | 3, 4           |

## Cases (EU)

| **Authority**                                                                                           | **Court**            | **Chapters** |
|---------------------------------------------------------------------------------------------------------|----------------------|--------------|
| Case C-406/10, *SAS Inst. Inc. v. World Programming Ltd.*, EU:C:2012:259 (May 2, 2012)                  | CJEU (Grand Chamber) | 2, 3, 5, 10  |
| Case C-13/20, *Top System SA v. Belgian State*, EU:C:2021:811 (Oct. 6, 2021)                            | CJEU (Fifth Chamber) | 2, 3, 10     |
| Case C-159/23, *Sony Comput. Ent. Eur. Ltd. v. Datel Design & Dev. Ltd.*, EU:C:2024:887 (Oct. 17, 2024) | CJEU (First Chamber) | 2, 8, 10     |

## Statutes, Regulations and Rulemaking

- 17 U.S.C. §§ 101 (definitions), 102(b), 106, 107, 109(a), 117, 301, 504(c)

- 17 U.S.C. § 512(c), (f), (g)

- 17 U.S.C. § 1201(a), (b), (c), (f)

- 37 C.F.R. § 201.40(b)(19)-(20) (2024)

- Exemptions to Permit Circumvention of Access Controls on Copyrighted Works, 91 Fed. Reg. 67,788 (proposed Oct. 28, 2026)

- Directive 2009/24/EC (Software Directive), arts. 1, 4, 5, 6, 8

- Copyright, Designs and Patents Act 1988, c. 48, ss. 50A, 50B, 50BA, 50C, 296A (UK)

## Agency Reports

- U.S. Copyright Office, *Copyright and Artificial Intelligence, Part 2: Copyrightability* (Jan. 2025)

- U.S. Copyright Office, *Copyright and Artificial Intelligence, Part 3: Generative AI Training* (pre-publication version May 2025)

## Licenses and Project Documents

- GNU Affero General Public License, version 3 (Free Software Foundation, 2007)

- Developer Certificate of Origin, version 1.1 (Linux Foundation)

- KOTOR II PC manual, "Software License / Limited Warranty" (LucasArts)

- GOG User Agreement (Gentoo-packaged copy; 2014 PDF); Steam Subscriber Agreement § 2.G (rev. Sept. 10, 2026)

- seedhartha/reone and modawan/reone READMEs; Lane, *KOTOR 1 GOG Reverse Engineering*, Deadlystream (Oct. 14, 2025)

## GitHub DMCA Repository Records

- Take-Two Interactive, DMCA notice (Feb. 19, 2021) and "legal action" notice (Sept. 29, 2021) (re3/reVC)

- re3/reVC counter-notices (Apr. 8, May 13 and June 10, 2021)

- Nintendo, DMCA notice (Oct. 23, 2026) (*Rhythm Tengoku*)

- Take-Two Interactive, DMCA notices (Dec. 1, 2026) (11 notices) and (Dec. 3, 2026) (10 notices)

- GitHub REST API repository status responses (Dec. 5, 2026)

## Secondary Sources

- Melville B. Nimmer & David Nimmer, *Nimmer on Copyright* (Lexis+) (cited sections not reviewed directly \[unverified\])

- Joseph Godfrey, *Super Mario Decompiled*, 12 Hastings Sci. & Tech. L.J. 1 (2020)

- Jorge Contreras, Laura Handley & Terrence Yang, *NEC v. Intel: Breaking New Ground in the Law of Copyright*, 3 Harv. J.L. & Tech. 209 (1990)

- *NEC v. Intel: A Guide to Using "Clean Room" Procedures as Evidence*, 10 Computer L.J. 453 (1990) (search-index text only \[unverified\])

- Gerard M. Donovan, *Clean room coding in the age of AI – who owns the code?*, Reed Smith (July 10, 2026)

- Jacob W. S. Schneider, *Decompiling Zelda*, Holland & Knight (Mar. 15, 2022)

- Benjamin Papp, *AI making software cloning easier, rattling tech industry*, KRON4 (2026) (quoting Mark Lemley)

- TorrentFreak reports (2020, 2021, 2026)

- Electronic Frontier Foundation, Coders' Rights Project, *Reverse Engineering FAQ*, https://www.eff.org/issues/coders/reverse-engineering-faq

# Appendix A. Verification Notes

This appendix shows how the guide was checked and what could not be checked. Read it before relying on any single statement.

## A.1 Method

1. **Source order.** Every quotation, pin cite, holding, date, court, judge and vote was checked against the primary texts first. Those texts are Caselaw Access Project (CAP) reporter text with star pages; official slip opinions from supremecourt.gov, cadc.uscourts.gov, cafc.uscourts.gov and ca9.uscourts.gov; the S.D. Cal. *Daybreak* order; CJEU judgments; statutes from Cornell LII and legislation.gov.uk; the Federal Register; Copyright Office reports; GitHub's DMCA repository; and the license texts. Secondary sources and a review of later citing decisions came second.

2. **Other primary sources.** All are free, official or public: 17 U.S.C. §§ 101, 102, 106, 109, 301 and 504 (Cornell LII); AGPL-3.0 (gnu.org); the DCO 1.1 (developercertificate.org); CDPA s. 50BA (legislation.gov.uk); the EUR-Lex pages for *Top System* and *Datel*; the Supreme Court docket for No. 25-449 (*Thaler*); and GitHub REST API repository responses (Dec. 5, 2026).

3. **Pin cites.** CAP text was searched for the governing star page. Footnote call pages were read from the CAP HTML page labels. Slip opinions are cited to slip pages, skipping the syllabus. The *Daybreak* order was searched after its line numbers were removed. The *Lotus* CAP text has OCR errors (for example, "uneopyrightable"). Quotations from it were checked against the scanned page.

4. **Holdings.** Each case was read for its posture (preliminary injunction, summary judgment, verdict, consent judgment or dismissal), the question actually decided and the reasons needed to decide it. Statements that went beyond that are labeled dicta, and limits are stated in the text and in Ch. 15.

5. **Quote check.** Every quotation in the guide was run through an automated match against the source texts, and each miss was checked by hand. A quotation that rests only on a secondary source is labeled that way in its footnote.

## A.2 Specific Points Checked

| **Item**               | **Finding**                                                                                                                                                                                                                                                                                                                                          | **Source**                                              |
|------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| *SAS* venue            | The Federal Circuit appeal came from the **E.D. Tex.** (Gilstrap, J.), applying Fifth Circuit law. The separate E.D.N.C. action (contract and fraud, Fourth Circuit) is a different case. It is described only from the Federal Circuit's account, and the Fourth Circuit opinion was not reviewed.                                                  | *SAS*, 64 F.4th 1319 (slip op. at 2-5, 10-11 & n.2)     |
| *MDY* n.12 pin         | Footnote 12 is called on **page 950**. Related: n.13 at 951, n.19 at 954.                                                                                                                                                                                                                                                                            | CAP page labels                                         |
| *Chamberlain* n.15 pin | Footnote 15 is called on **page 1200**. Related: n.14 at 1199, n.17 at 1202.                                                                                                                                                                                                                                                                         | CAP page labels                                         |
| *New Kids* n.7 pin     | Footnote 7 is called on **page 308**, attached to the second element of the three-part test.                                                                                                                                                                                                                                                         | CAP page labels                                         |
| *ABKCO* page           | Subconscious-copying liability is at **997-99**.                                                                                                                                                                                                                                                                                                     | CAP text                                                |
| *NEC* quotation        | The case is *NEC Corp. v. Intel Corp.*, No. C-84-20799 (N.D. Cal. Feb. 6, 1989). Its holdings are corroborated by Contreras, Handley & Yang, 3 Harv. J.L. & Tech. 209, 209 n.1 & 213 n.24 (1990) (citing slip op. at 36), and by search-index excerpts. **The full opinion was not obtained free.** The quotation and pin remain **\[unverified\]**. | Contreras, Handley & Yang (1990); search-index excerpts |
| re3 GitHub status      | The GitHub API returns "Repository access blocked" (reason dmca), dated 2021-09-30T17:33:39Z (1:33 p.m. EDT, Sept. 30, 2021). reVC returns Not Found. **The repositories are not live**; they have been blocked since Sept. 30, 2021.                                                                                                                | GitHub REST API (Dec. 5, 2026)                          |

## A.3 Items Still Unverified

1. ***NEC v. Intel*:** the full text, the pin and the quoted language (see A.2).

2. **Slip-only pins.** Reporter volumes and first pages for *Google* (593 U.S. 1), *Warhol* (598 U.S. 508), *Cox* (607 U.S. 583), *Thaler* (130 F.4th 1039), *Green* (111 F.4th 81), *SAS* (64 F.4th 1319) and *Skidmore* (952 F.3d 1051) match the Lexis+ headers. Pins are to **slip opinions**, because reporter pages were not available free. *Lotus*, 516 U.S. 233, is cited without a pin.

3. ***Daybreak* later history.** Only the Sept. 19, 2025 order granting a preliminary injunction (ECF No. 66) was read. Any appeal, settlement or final judgment was not reviewed, because the free CourtListener API required authentication.

4. ***Papenhoff* settlement terms.** These are not public. Only the Apr. 3, 2023 stipulated dismissal of the named defendants was reviewed.

5. **GOG and KOTOR II license texts.** The KOTOR II license is quoted from the retail manual. Whether the GOG installer shows the same text was not verified. GOG User Agreement text comes from a Gentoo-packaged copy and a 2014 PDF. The live agreement was not fetched. The GOG store-page statements (including the \$9.99 price) were not re-checked against the live page.

6. **Unchecked quotations.** These were not checked against the original source: *Nimmer on Copyright*; Holland & Knight (Schneider); KRON4 (quoting Mark Lemley); Reed Smith (Donovan); TorrentFreak reports, including the "getting sued" remark; the E.D.N.C. *SAS* history; and *NEC v. Intel: A Guide to Using "Clean Room" Procedures*, 10 Computer L.J. 453.

7. **Later treatment.** The notes in A.4 rest on summaries and the first page of citing decisions. Most citing decisions were not read in full.

8. **Facts about third parties.** Take-Two's notices state Take-Two's allegations (for example, that GTA VI material was leaked). The guide does not adopt them. Why particular repositories disappeared, other than those covered by a posted notice, is not known.

9. **Copyright Office Part 3** is the pre-publication version. The **2027 NPRM** dates are proposed and may change.

10. **Points not checked against the opinion texts.** *Sega* and *Vault* on § 117 (§ 4.6); the donation revenue, the estoppel ruling and the injunction's reach in *Daybreak* (§ 5.5); the *Bowers* majority's treatment of *Atari* and of damages (§ 6.1); the *SAS* jury verdict (§ 6.2); game rules and trade dress in *Tetris* (§ 8.3); ordinary distribution acts in *Grokster* (§ 8.4); the stipulated finding in *Yuzu* (§ 9.2); the jurisdiction allegation in *Papenhoff* (§ 9.6); *Datel* ¶ 48 (§ 10.2); and two checklist items (Chapter 14).

*Confirmed against primary sources:* the *Top System* and *Datel* ECLIs, chambers and dates (EUR-Lex); *Thaler*'s certiorari denial on Mar. 2, 2026 (Supreme Court docket); the *Micro Star* n.5 placement (page 1112); the *Sega* n.7 placement (page 1524); the *Yuzu* consent judgment (ECF No. 11, Mar. 6, 2024); and the Steam Subscriber Agreement revision date (Sept. 10, 2026).

## A.4 Later Treatment (as of Dec. 5, 2026)

| **Authority**                     | **Later treatment**                                                                          | **Effect on this guide**                                                              |
|-----------------------------------|----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| *Sega*, 977 F.2d 1510             | Distinguished (D. Mass. 1993; S.D.N.Y. 2022); cited approvingly in *Google* (parentheticals) | Holding intact; 9th Cir. only                                                         |
| *Connectix*, 203 F.3d 596         | Distinguished by district courts; no negative appellate history                              | Intact; 9th Cir. only                                                                 |
| *Atari*, 975 F.2d 832             | Criticized by citing decisions; no negative appellate history                                | Use for the authorized-copy rule                                                      |
| *Bateman*, 79 F.3d 1532           | Distinguished (S.D.N.Y. 2008)                                                                | Intact; n.18 is dicta                                                                 |
| *Google*, 593 U.S. 1              | No specific negative case                                                                    | Intact; copyrightability assumed                                                      |
| *Warhol*, 598 U.S. 508            | None noted                                                                                   | Intact                                                                                |
| *Altai*, 982 F.2d 693             | Distinguished by *Lotus* (1st Cir.)                                                          | Intact                                                                                |
| *NEC v. Intel*                    | One unidentified negative treatment; followed on substantial similarity (1st Cir. 1996)      | Evidentiary point only; text unverified                                               |
| *Bright Tunes*, 420 F. Supp. 177  | Distinguished (2d Cir. 2011)                                                                 | Intact                                                                                |
| *Skidmore*, 952 F.3d 1051         | No negative appellate history                                                                | Intact                                                                                |
| *Lotus*, 49 F.3d 807              | Aff'd by equally divided Court                                                               | 1st Cir. only                                                                         |
| *SAS* (Fed. Cir.), 64 F.4th 1319  | None                                                                                         | Intact; burden holding                                                                |
| *Bowers*, 320 F.3d 1317           | Criticized (S.D.N.Y. 2024)                                                                   | Persuasive only                                                                       |
| *Davidson*, 422 F.3d 630          | Distinguished (D. Mass. 2006; S.D.N.Y. 2015)                                                 | Intact; limited by concessions                                                        |
| *Vault*, 847 F.2d 255             | Criticized (D.P.R. 2014); distinguished                                                      | State-statute preemption holding only                                                 |
| *ProCD*, 86 F.3d 1447             | None noted                                                                                   | Intact; reverse-engineering remarks are dicta                                         |
| *MDY*, 629 F.3d 928               | Possible negative treatment (not reviewed)                                                   | Cite as amended                                                                       |
| *Vernor*, 621 F.3d 1102           | No negative history                                                                          | Intact                                                                                |
| *Corley*, 273 F.3d 429            | No subsequent history                                                                        | Intact                                                                                |
| *Reimerdes*, 111 F. Supp. 2d 294  | Aff'd as Corley; possible negative treatment (not reviewed)                                  | Cited for § 1201(f) reading at 320 and for "effective" measures at 317-18 (text read) |
| *Chamberlain*, 381 F.3d 1178      | Distinguished (S.D.N.Y. 2026; D.N.J. 2015); rejected by *MDY*                                | Not followed in 9th Cir.                                                              |
| *Lexmark*, 387 F.3d 522           | Irreparable-harm presumption only (6th Cir. 2022)                                            | § 1201 holding intact                                                                 |
| *Green*, 111 F.4th 81             | None                                                                                         | Intact; facial challenge only                                                         |
| *Micro Star*, 154 F.3d 1107       | Irreparable-harm presumption only (post-*eBay*)                                              | Derivative-work holding intact                                                        |
| *Galoob*, 964 F.2d 965            | Distinguished; criticized (N.D. Ill. 1996)                                                   | Intact                                                                                |
| *Tetris*, 863 F. Supp. 2d 394     | None                                                                                         | Intact                                                                                |
| *Sony v. Universal*, 464 U.S. 417 | Superseded by statute only to the extent the DMCA broadened owners' rights (N.D. Cal. 2009)  | Contributory standard intact                                                          |
| *Grokster*, 545 U.S. 913          | One N.D. Ga. 2022 patent-context remark                                                      | Intact                                                                                |
| *Cox*, 607 U.S. 583               | Mixed early treatment in about 49 citing decisions                                           | New; watch lower-court application                                                    |
| *New Kids*, 971 F.2d 302          | Burden-shifting questioned (D. Colo. 2009)                                                   | Core test intact                                                                      |
| *Lenz*, 815 F.3d 1145             | No negative history                                                                          | Intact                                                                                |
| *Thaler*, 130 F.4th 1039          | Cert. denied Mar. 2, 2026 (docket confirmed)                                                 | Intact                                                                                |
| *Daybreak* (S.D. Cal. 2025)       | Later history not reviewed                                                                   | Persuasive; PI posture                                                                |
| *ABKCO*, 722 F.2d 988             | None reviewed                                                                                | Subconscious-copying point only                                                       |

*Note:* These entries summarize how later decisions have treated each authority. Most citing decisions were not read in full. Check later treatment before relying on any case.

[^1]: Electronic Frontier Foundation, Coders' Rights Project, *Reverse Engineering FAQ*, https://www.eff.org/issues/coders/reverse-engineering-faq (accessed Dec. 5, 2026).

[^2]: Binding map compiled from the courts' identities and the opinions' own choice-of-law statements: *Atari Games Corp. v. Nintendo of Am. Inc.*, 975 F.2d 832, 837 (Fed. Cir. 1992) (applying "the law as interpreted by the regional circuits"); *Bowers v. Baystate Techs., Inc.*, 320 F.3d 1317, 1322-23 (Fed. Cir. 2003) (First Circuit law); *SAS Inst., Inc. v. World Programming Ltd.*, 64 F.4th 1319 (Fed. Cir. 2023) (slip op. at 14) (Fifth Circuit law). *Lotus Dev. Corp. v. Borland Int'l, Inc.*, 49 F.3d 807 (1st Cir. 1995), *aff'd by an equally divided Court*, 516 U.S. 233 (1996), binds in the First Circuit only.

[^3]: reone README, Legal section (identical in https://github.com/seedhartha/reone and https://github.com/modawan/reone) (accessed Dec. 5, 2026). The README also says that "reone is explicitly a non-commercial project" and that it is "developed and tested against unmodded Steam versions." These are the project's self-descriptions and were not independently audited.

[^4]: Lane, *KOTOR 1 GOG Reverse Engineering*, Deadlystream (Oct. 14, 2025), https://deadlystream.com/topic/11948-kotor-1-gog-reverse-engineering/ (accessed Dec. 5, 2026).

[^5]: *Sega Enters. Ltd. v. Accolade, Inc.*, 977 F.2d 1510, 1527-28 (9th Cir. 1992); *Sony Comput. Ent., Inc. v. Connectix Corp.*, 203 F.3d 596, 602, 608 (9th Cir. 2000). In *Sega* the court reversed a preliminary injunction; in *Connectix* it reversed one and directed that it be dissolved, *id.* at 599.

[^6]: *Atari Games Corp. v. Nintendo of Am. Inc.*, 975 F.2d 832, 843-44 (Fed. Cir. 1992) (applying Ninth Circuit law); *Bateman v. Mnemonics, Inc.*, 79 F.3d 1532, 1539 n.18 (11th Cir. 1996) (dicta: "the issue is not directly before us on appeal"); *Google LLC v. Oracle Am., Inc.*, 593 U.S. 1 (2021) (slip op. at 17) (citation parentheticals).

[^7]: *Sega*, 977 F.2d at 1525 n.8 ("We do not intend to suggest that disassembly is always the only available means of access to those aspects of a computer program that are unprotected by copyright.").

[^8]: *Atari*, 975 F.2d at 843.

[^9]: *Sega*, 977 F.2d at 1528; *Atari*, 975 F.2d at 844; *Connectix*, 203 F.3d at 600, 609.

[^10]: *Daybreak Game Co. v. Takahashi*, No. 3:25-cv-01489-BAS-BLM, 2025 U.S. Dist. LEXIS 184722 (S.D. Cal. Sept. 19, 2025) (Order Granting Motion for Preliminary Injunction, ECF No. 66) (slip op. at 9-10, 14-15, 23-25). A preliminary-injunction ruling on likelihood of success; not a final judgment. Later history was not reviewed \[unverified\].

[^11]: 17 U.S.C. § 102(b); *Comput. Assocs. Int'l, Inc. v. Altai, Inc.*, 982 F.2d 693, 706-11 (2d Cir. 1992); *Bateman*, 79 F.3d at 1547; *Lotus Dev. Corp. v. Borland Int'l, Inc.*, 49 F.3d 807, 815 (1st Cir. 1995), *aff'd by an equally divided Court*, 516 U.S. 233 (1996); *Google*, slip op. at 15, 24, 35; *SAS Inst., Inc. v. World Programming Ltd.*, 64 F.4th 1319 (Fed. Cir. 2023) (slip op. at 16-17).

[^12]: *Sega*, 977 F.2d at 1526; *Bright Tunes Music Corp. v. Harrisongs Music, Ltd.*, 420 F. Supp. 177, 180-81 (S.D.N.Y. 1976), *aff'd in relevant part sub nom. ABKCO Music, Inc. v. Harrisongs Music, Ltd.*, 722 F.2d 988, 997-99 (2d Cir. 1983); *Skidmore v. Led Zeppelin*, 952 F.3d 1051 (9th Cir. 2020) (en banc) (slip op. at 7, 32); *NEC Corp. v. Intel Corp.*, 1989 U.S. Dist. LEXIS 1409, 10 U.S.P.Q.2d 1177 (N.D. Cal. Feb. 6, 1989) \[unverified: full opinion not obtained; see Chapter 5\].

[^13]: *Bowers v. Baystate Techs., Inc.*, 320 F.3d 1317, 1323-26 (Fed. Cir. 2003); *id.* at 1335-38 (Dyk, J., concurring in part and dissenting in part); *Davidson & Assocs. v. Jung*, 422 F.3d 630, 638 n.9, 639 (8th Cir. 2005); *ProCD, Inc. v. Zeidenberg*, 86 F.3d 1447, 1449, 1454-55 (7th Cir. 1996); *Vault Corp. v. Quaid Software Ltd.*, 847 F.2d 255, 270 (5th Cir. 1988).

[^14]: *ProCD*, 86 F.3d at 1454; *MDY Indus., LLC v. Blizzard Ent., Inc.*, 629 F.3d 928, 939-41 (9th Cir. 2010), *as amended on denial of reh'g* (Feb. 17, 2011).

[^15]: *Universal City Studios, Inc. v. Corley*, 273 F.3d 429, 443 (2d Cir. 2001); *Green v. U.S. Dep't of Justice*, 111 F.4th 81 (D.C. Cir. 2024) (slip op. at 16, 21-22 n.1); *MDY*, 629 F.3d at 950 & n.12, 952; *Chamberlain Grp., Inc. v. Skylink Techs., Inc.*, 381 F.3d 1178, 1202 (Fed. Cir. 2004).

[^16]: *Davidson*, 422 F.3d at 641-42; *Universal City Studios, Inc. v. Reimerdes*, 111 F. Supp. 2d 294, 320 (S.D.N.Y. 2000), *aff'd sub nom. Corley*, 273 F.3d 429; *Lexmark Int'l, Inc. v. Static Control Components, Inc.*, 387 F.3d 522, 550-51 (6th Cir. 2004); *MDY*, 629 F.3d at 954 n.19; *Chamberlain*, 381 F.3d at 1200 n.15; 37 C.F.R. § 201.40(b)(19) (2024).

[^17]: *Micro Star v. FormGen Inc.*, 154 F.3d 1107, 1112-13 (9th Cir. 1998); *Lewis Galoob Toys, Inc. v. Nintendo of Am., Inc.*, 964 F.2d 965, 967-69, 972 (9th Cir. 1992); *Tetris Holding, LLC v. Xio Interactive, Inc.*, 863 F. Supp. 2d 394, 410 (D.N.J. 2012).

[^18]: *Cox Commc'ns, Inc. v. Sony Music Ent.*, 607 U.S. 583 (2026) (slip op. at 7-9); *Sony Corp. of Am. v. Universal City Studios, Inc.*, 464 U.S. 417, 442 (1984); *Metro-Goldwyn-Mayer Studios Inc. v. Grokster, Ltd.*, 545 U.S. 913, 936-37 (2005).

[^19]: *Lenz v. Universal Music Corp.*, 815 F.3d 1145, 1148, 1153-54 (9th Cir. 2016); Joint Stipulation of Dismissal, *Take-Two Interactive Software, Inc. v. Papenhoff*, No. 3:21-cv-06831-TSH (N.D. Cal. Apr. 3, 2023), ECF No. 47; Final Judgment and Permanent Injunction, *Nintendo of Am. Inc. v. Tropic Haze LLC*, No. 1:24-cv-00082-JJM-LDA (D.R.I. Mar. 6, 2024), ECF No. 11.

[^20]: Directive 2009/24/EC, arts. 5(3), 6, 8; Copyright, Designs and Patents Act 1988, c. 48, ss. 50B, 50BA, 296A (UK); Case C-406/10, *SAS Inst. Inc. v. World Programming Ltd.*, EU:C:2012:259, ¶¶ 39-46, 53, 62; Case C-13/20, *Top System SA v. Belgian State*, ¶¶ 53, 74; Case C-159/23, *Sony Comput. Ent. Eur. Ltd. v. Datel Design & Dev. Ltd.*, ¶ 52.

[^21]: *Thaler v. Perlmutter*, 130 F.4th 1039 (D.C. Cir. 2025) (slip op. at 3, 18-20), *cert. denied*, No. 25-449 (U.S. Mar. 2, 2026); U.S. Copyright Office, *Copyright and Artificial Intelligence, Part 2: Copyrightability* iii (Jan. 2025).

[^22]: 17 U.S.C. § 106(1)-(2); *cf.* Directive 2009/24/EC, art. 4(1)(a)-(b) (reproduction and "translation, adaptation, arrangement and any other alteration" are restricted acts in the EU).

[^23]: 17 U.S.C. § 107.

[^24]: *Sega*, 977 F.2d at 1518-19.

[^25]: *Id.* at 1527-28; *see also id.* at 1518 (stating the same rule). On the posture and the header file, *see id.* at 1514-16; *id.* at 1524 n.7 ("Sega's key appears to be functional").

[^26]: *Id.* at 1523.

[^27]: *Id.* at 1525 n.8, 1528.

[^28]: *Connectix*, 203 F.3d at 598-99, 601-02, 606-08.

[^29]: *Atari*, 975 F.2d at 842-43.

[^30]: *Id.* at 836, 841, 843-45 (injunction affirmed; unnecessary instructions "suggest copying, not independent creation").

[^31]: *Bateman*, 79 F.3d at 1539 n.18.

[^32]: *Google*, slip op. at 17; *see also id.* at 34 (citing *Connectix* and *Sega* on the danger of interface lock-in).

[^33]: 4 Melville B. Nimmer & David Nimmer, *Nimmer on Copyright* § 13F.05\[B\]\[1\] (Lexis+ ed., accessed Dec. 5, 2026) (the treatise was not available for direct review \[unverified\]).

[^34]: Joseph Godfrey, *Super Mario Decompiled*, 12 Hastings Sci. & Tech. L.J. 1, 4 (2020). A short student essay; useful as argument, not authority.

[^35]: *Atari*, 975 F.2d at 843.

[^36]: *Sega*, 977 F.2d at 1527-28.

[^37]: *Connectix*, 203 F.3d at 603-05.

[^38]: *Atari*, 975 F.2d at 844.

[^39]: *Warhol*, slip op. at 16, 19.

[^40]: *Id.* at 20-21 n.8.

[^41]: 17 U.S.C. § 117(a)(1)-(2).

[^42]: *Vernor v. Autodesk, Inc.*, 621 F.3d 1102, 1110-11 (9th Cir. 2010).

[^43]: LucasArts, *Star Wars Knights of the Old Republic II: The Sith Lords* PC manual, "Software License / Limited Warranty"; GOG User Agreement §§ 2.1, 3.3 (Gentoo-packaged "GOG-EULA" copy, undated, https://mirrors.kernel.org/gentoo-portage/licenses/GOG-EULA). Whether the GOG installer of KOTOR II displays the same license text is unverified \[unverified\].

[^44]: 17 U.S.C. § 102(b).

[^45]: *Altai*, 982 F.2d at 696-97, 699-700, 706-11, 721 (Altimari, J., concurring in part and dissenting in part).

[^46]: *Bateman*, 79 F.3d at 1545-47.

[^47]: *Lotus*, 49 F.3d at 815, *aff'd by an equally divided Court*, 516 U.S. 233 (1996). The CAP text of the First Circuit opinion has an OCR error ("uneopyrightable"); the quotation is corrected.

[^48]: *SAS* (Fed. Cir.), slip op. at 2-5, 24 (Reyna, J.); *id.* (Newman, J., dissenting). A separate North Carolina action between the same parties (E.D.N.C.) produced the contract and fraud verdicts discussed in Chapter 6.

[^49]: *Google*, slip op. at 15, 35.

[^50]: Case C-406/10, *SAS Inst. Inc. v. World Programming Ltd.*, EU:C:2012:259, ¶¶ 39-40, 43-46 (Grand Chamber, May 2, 2012). The first quotation is at ¶ 39 (repeated in ¶ 46 and the operative part).

[^51]: *ABKCO Music, Inc. v. Harrisongs Music, Ltd.*, 722 F.2d 988, 997 (2d Cir. 1983) (quoting *Warner Bros. v. Am. Broad. Cos.*).

[^52]: *Bright Tunes*, 420 F. Supp. at 180-81, *aff'd in relevant part*, *ABKCO*, 722 F.2d at 997-99.

[^53]: *Sega*, 977 F.2d at 1526.

[^54]: *Altai*, 982 F.2d at 699-700.

[^55]: *NEC Corp. v. Intel Corp.*, No. C-84-20799, 1989 U.S. Dist. LEXIS 1409, 1989 WL 67434, 10 U.S.P.Q.2d 1177 (N.D. Cal. Feb. 6, 1989) (Gray, J.); *see* Jorge Contreras, Laura Handley & Terrence Yang, *NEC v. Intel: Breaking New Ground in the Law of Copyright*, 3 Harv. J.L. & Tech. 209, 209 n.1, 213 & n.24 (1990) (docket and Westlaw numbers; reporting the clean-room finding, slip op. at 36); corroborated by search-index excerpts.

[^56]: *Skidmore*, slip op. at 7, 32.

[^57]: *Atari*, 975 F.2d at 845.

[^58]: Godfrey, *supra* note 34, at 6, 7, 11.

[^59]: *Daybreak*, slip op. at 9 (quoting Defs.' Opp'n), 30.

[^60]: *Id.* at 9-10 (citing *Sega*, 977 F.2d at 1522).

[^61]: *Id.* at 14-15.

[^62]: *Id.* at 16-18.

[^63]: *Id.* at 23-25.

[^64]: *Bowers*, 320 F.3d at 1320, 1323-26.

[^65]: *Id.* at 1335-37 (Dyk, J., concurring in part and dissenting in part). The CAP text places Judge Dyk's opinion at 1335-38.

[^66]: *Davidson*, 422 F.3d at 639.

[^67]: *Id.* at 638 n.9, 639-42.

[^68]: *ProCD*, 86 F.3d at 1454-55.

[^69]: *Vault*, 847 F.2d at 269-70.

[^70]: *See* Godfrey, *supra* note 34, at 4 (describing *Vault* and *Bowers* as "the subject of a circuit split").

[^71]: *MDY*, 629 F.3d at 941.

[^72]: Compl. ¶ 40, *Take-Two Interactive Software, Inc. v. Papenhoff*, No. 3:21-cv-06831-TSH (N.D. Cal. Sept. 2, 2021), ECF No. 1; 17 U.S.C. § 504(c).

[^73]: DMCA Notice from Take-Two Interactive (Dec. 1, 2026), https://github.com/github/dmca/blob/master/2026/12/2026-12-01-take-two-6.md (citing Rockstar Games terms § 2.3).

[^74]: *SAS* (Fed. Cir.), slip op. at 10-11 n.2 (citing *SAS Inst. Inc. v. World Programming Ltd.*, 874 F.3d 370, 377 (4th Cir. 2017)).

[^75]: KOTOR II manual license, *supra* note 43.

[^76]: GOG User Agreement §§ 2.2, 11.1(b)-(c), 14.1 (Gentoo copy), *supra* note 43; GOG.com User Agreement § 9(b) (PDF created Nov. 21, 2014). Whether GOG's current live agreement uses the same words was not confirmed against the live page \[unverified\].

[^77]: Steam Subscriber Agreement § 2.G, https://store.steampowered.com/subscriber_agreement/ (viewed Dec. 5, 2026; "last updated on September 10, 2026").

[^78]: seedhartha/reone, README, https://github.com/seedhartha/reone (accessed Dec. 5, 2026).

[^79]: 17 U.S.C. § 1201(a)(1)(A), (a)(2), (b)(1), (c)(1).

[^80]: *Corley*, 273 F.3d at 443, 458-59.

[^81]: *Id.* at 444.

[^82]: *Green*, slip op. at 16.

[^83]: *MDY*, 629 F.3d at 950 n.12.

[^84]: *Id.* at 950, 952.

[^85]: *Chamberlain*, 381 F.3d at 1202; *see id.* at 1199 n.14, 1200 n.15, 1202 n.17.

[^86]: *Green*, slip op. at 21-22 n.1.

[^87]: 17 U.S.C. § 1201(a)(3)(B).

[^88]: *Lexmark*, 387 F.3d at 546-49; *id.* at 551-53 (Merritt, J., concurring); *id.* at 553-65 (Feikens, J., concurring in part and dissenting in part).

[^89]: *MDY*, 629 F.3d at 952-54.

[^90]: *Daybreak*, slip op. at 16-18.

[^91]: Jacob W. S. Schneider, *Decompiling Zelda: An Introduction to Understanding Machine Code and Decompiling*, Holland & Knight (Mar. 15, 2022) (quotation not checked against the original \[unverified\]). Treat it as a threat model, not authority.

[^92]: DMCA Notice from Nintendo (Oct. 23, 2026), https://github.com/github/dmca/blob/master/2026/10/2026-10-23-nintendo.md.

[^93]: 17 U.S.C. § 1201(f)(1)-(4). Section 1201(f)(4) defines "interoperability" as "the ability of computer programs to exchange information, and of such programs mutually to use the information which has been exchanged."

[^94]: *Davidson*, 422 F.3d at 641-42.

[^95]: *Universal City Studios, Inc. v. Reimerdes*, 111 F. Supp. 2d 294, 320 (S.D.N.Y. 2000), *aff'd sub nom. Corley*, 273 F.3d 429.

[^96]: *Lexmark*, 387 F.3d at 550-51.

[^97]: *MDY*, 629 F.3d at 954 n.19; *Chamberlain*, 381 F.3d at 1200 n.15.

[^98]: 37 C.F.R. § 201.40(b)(19)(i)-(ii) (2024). Paragraph (b)(20) (software preservation) excludes video games.

[^99]: 17 U.S.C. § 1201(a)(1)(E).

[^100]: Exemptions to Permit Circumvention of Access Controls on Copyrighted Works, 91 Fed. Reg. 67,788, 67,788, 67,799, 67,805-06 (proposed Oct. 28, 2026). **The Federal Register text spans pages** 67,788-67,808.

[^101]: GOG.com, *Star Wars: Knights of the Old Republic II: The Sith Lords*, https://www.gog.com/en/game/star_wars_knights_of_the_old_republic_ii_the_sith_lords (viewed Dec. 5, 2026; not re-checked against the live page \[unverified\]).

[^102]: Lane, Deadlystream topic, *supra* note 4 (post of Nov. 17, 2025).

[^103]: *Galoob*, 964 F.2d at 967-69, 971-72.

[^104]: *Id.* at 972 (Rymer, J., concurring in the judgment).

[^105]: *Micro Star*, 154 F.3d at 1113.

[^106]: Case C-159/23, *Sony Comput. Ent. Eur. Ltd. v. Datel Design & Dev. Ltd.*, EU:C:2024:887, ¶¶ 29, 38, 50-52 & operative part (First Chamber, Oct. 17, 2024). ECLI, chamber and date confirmed against EUR-Lex.

[^107]: Nintendo Rhythm Tengoku notice, *supra* note 92 ("See generally Micro Star v. FormGen Inc., 154 F.3d 1107 (9th Cir. 1998)").

[^108]: *Micro Star*, 154 F.3d at 1110, 1112-13.

[^109]: *Id.* at 1109, 1114. The irreparable-harm presumption on which the court relied, *id.* at 1109, was abrogated by later Ninth Circuit decisions applying *eBay Inc. v. MercExchange, L.L.C.*, 547 U.S. 388 (2006); *see* *Daybreak*, slip op. at 25 (citing *Flexible Lifeline Sys., Inc. v. Precision Lift, Inc.*, 654 F.3d 989, 994-95 (9th Cir. 2011)).

[^110]: *Micro Star*, 154 F.3d at 1112 n.5 (footnote call on page 1112, confirmed from the CAP page labels).

[^111]: *Tetris Holding, LLC v. Xio Interactive, Inc.*, 863 F. Supp. 2d 394, 410 (D.N.J. 2012).

[^112]: Benjamin Papp, *AI making software cloning easier, rattling tech industry*, KRON4 (2026) (quoting Prof. Mark Lemley), https://www.kron4.com/news/technology-ai/ai-making-software-cloning-easier-rattling-tech-industry/amp/ (exact publication date not shown; quotation not checked against the original \[unverified\]).

[^113]: KOTOR II manual license, *supra* note 43.

[^114]: *Cox*, slip op. at 7-8.

[^115]: *Sony*, 464 U.S. at 442; *Grokster*, 545 U.S. at 936-37.

[^116]: *Cox*, slip op. at 2, 6; *id.* (Sotomayor, J., concurring in the judgment).

[^117]: Godfrey, *supra* note 34, at 10.

[^118]: DMCA Notice from Take-Two Interactive (Dec. 1, 2026), https://github.com/github/dmca/blob/master/2026/12/2026-12-01-take-two-2.md.

[^119]: *Take-Two Targets Hundreds of GTA V Mobile Ports on GitHub Ahead of GTA VI Launch (Update)*, TorrentFreak (2026), https://torrentfreak.com/take-two-targets-hundreds-of-gta-v-mobile-ports-on-github-ahead-of-gta-vi-launch/.

[^120]: *New Kids on the Block v. News Am. Publ'g, Inc.*, 971 F.2d 302, 308 & n.7 (9th Cir. 1992).

[^121]: Compl. ¶¶ 36-49 (Claims I-II), *Papenhoff*, ECF No. 1; *id.* ¶ 40.

[^122]: *Id.* ¶ 28.

[^123]: Answer & Affirmative Defenses ¶¶ 24, 28 & First Affirmative Defense ¶¶ 2-3, at 11, 14, 25-26, *Papenhoff*, ECF No. 24 (Nov. 12, 2021).

[^124]: Joint Stipulation of Dismissal at 1, *Papenhoff*, ECF No. 47 (Apr. 3, 2023).

[^125]: GitHub REST API responses for repos/GTAmodding/re3 and repos/GTAmodding/reVC, retrieved Dec. 5, 2026; DMCA Notice from Take-Two Interactive (Sept. 29, 2021), https://github.com/github/dmca/blob/master/2021/09/2021-09-29-take-two-legal-action/2021-09-29-take-two-legal-action.md. The block timestamp in the API response is 2021-09-30T17:33:39Z.

[^126]: Compl. ¶¶ 74-130 (Counts One-Five), *Nintendo of Am. Inc. v. Tropic Haze LLC*, No. 1:24-cv-00082-JJM-LDA (D.R.I. Feb. 26, 2024), ECF No. 1.

[^127]: Final Judgment and Permanent Injunction, *Tropic Haze*, ECF No. 11 (Mar. 6, 2024) (McConnell, C.J.).

[^128]: DMCA Notice from Nintendo (Oct. 23, 2026), *supra* note 92.

[^129]: GitHub REST API response for repos/arthurtilly/rhythmtengoku, retrieved Dec. 5, 2026 (block created 2026-10-23T16:24:00Z).

[^130]: DMCA Notices from Take-Two Interactive (Dec. 1, 2026) (11 notices) and (Dec. 3, 2026) (10 notices), https://github.com/github/dmca/tree/master/2026/12*. The total sums the network sizes GitHub stated in each processing note; networks may overlap.*

[^131]: *E.g.*, DMCA Notice from Take-Two Interactive (Dec. 1, 2026), https://github.com/github/dmca/blob/master/2026/12/2026-12-01-take-two-10.md; *id.* 2026-12-01-take-two-11.md (arcade-game clone).

[^132]: GitHub REST API responses retrieved Dec. 5, 2026, about 10:56 p.m. EST*. The sm64 repository's CC0 tag cannot license Nintendo's underlying rights.*

[^133]: Andy Maxwell, *Nintendo Lawyers File Copyright Complaints Against Super Mario 64 PC Port*, TorrentFreak (May 2020) (quotation not checked against the original \[unverified\]).

[^134]: Godfrey, *supra* note 34, at 11.

[^135]: 17 U.S.C. § 512(c)(3), (f).

[^136]: *Lenz v. Universal Music Corp.*, 815 F.3d 1145, 1148, 1153-54, 1156 (9th Cir. 2016) (Tallman, J.); *id.* at 1158-60 (M. Smith, J., concurring in part and dissenting in part).

[^137]: 17 U.S.C. § 512(g)(2)(C), (g)(3)(C).

[^138]: *Id.* § 512(g)(3)(D).

[^139]: Compl. ¶¶ 43-49 (Claim II), *Papenhoff*, ECF No. 1; DMCA counter-notices (Apr. 8, May 13 and June 10, 2021), https://github.com/github/dmca/tree/master/2021*.*

[^140]: Directive 2009/24/EC of the European Parliament and of the Council of 23 April 2009 on the legal protection of computer programs (codified version), art. 1(2), 2009 O.J. (L 111) 16.

[^141]: *Id.* arts. 5(3), 6(1), 8.

[^142]: CJEU *SAS*, ¶¶ 39, 43-46, 50-62. Decided under Directive 91/250, since codified as Directive 2009/24.

[^143]: Case C-13/20, *Top System SA v. Belgian State*, EU:C:2021:811, ¶¶ 53, 59-74 & operative part (Fifth Chamber, Oct. 6, 2021). ECLI, chamber and date confirmed against EUR-Lex.

[^144]: *Datel*, ¶ 52.

[^145]: Copyright, Designs and Patents Act 1988, c. 48, ss. 50A, 50B(1)-(4), 50BA, 50C, 296A (UK) (legislation.gov.uk).

[^146]: Directive 2009/24/EC, art. 6(2)(b)-(c), 6(3); *accord* CDPA s. 50B(3)(c)-(d).

[^147]: KOTOR II manual license, *supra* note 43.

[^148]: *Thaler v. Perlmutter*, 130 F.4th 1039 (D.C. Cir. 2025) (slip op. at 3), *cert. denied*, No. 25-449 (U.S. Mar. 2, 2026) (petition denied Mar. 2, 2026, per the Supreme Court docket).

[^149]: *Id.* (slip op. at 3, 18-20, 23) (waiver of the argument that Dr. Thaler was the author).

[^150]: U.S. Copyright Office, *Copyright and Artificial Intelligence, Part 2: Copyrightability* iii (Jan. 2025).

[^151]: GNU Affero General Public License v3, § 13; Developer Certificate of Origin, Version 1.1, cl. (a).

[^152]: Gerard M. Donovan, *Clean room coding in the age of AI – who owns the code?*, Reed Smith Tech. L. Dispatch (July 10, 2026) (quotation not checked against the original \[unverified\]). The post concerns a software library rewrite, not games.

[^153]: U.S. Copyright Office, *Copyright and Artificial Intelligence, Part 3: Generative AI Training* 52, 107 (pre-publication version May 2025).

[^154]: seedhartha/reone README, *supra* note 78; 17 U.S.C. § 512(f), (g)(3)(C).

[^155]: GOG.com, KOTOR II page, *supra* note 101 (listed at \$9.99 when viewed Dec. 5, 2026 \[unverified\]).

[^156]: 37 C.F.R. § 201.40(b)(19)(ii) (2024); 17 U.S.C. § 107(4).

[^157]: Godfrey, *supra* note 34, at 9.

[^158]: Take-Two notices (Dec. 1 and 3, 2026), *supra* note 130.
