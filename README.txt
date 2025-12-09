oneTesla TS was an early (second commercially available, first to enter any sort of series production) DRSSTC kit. The project spun out of the MIT makerspace MITERS (miters.mit.edu), raised $500K across two viral Kickstarter campaigns, and went on to sell several thousand units, making it probably the most-built Tesla coil in history.

This open-source release is an ongoing effort to make the design available to the general public, after the recent discovery that no direct successor to this coil is available from any third parties.

== A brief description ==

The 'TS' was designed to be as dead simple as possible: direct feedback from a current transformer clipped by a pair of diodes and a Schmitt trigger was fed into a flip-flop to synchronize the interrupter pulses with the zero crossings of the primary current. It pioneered some innovative small-coil design choices that to this day remain rather controversial:

* A single CD940C-series film capacitor as the resonant capacitor. Lore back then was you couldn't build a DRSSTC out of the 940's without failures, but we had maybe one tank cap failure during the entire known lifetime of the product, so the lore, as often is, was wrong.

* A completely cable free design built out of 2oz copper, TO-247 IGBTs, and through-hole SMPS-style DC link capacitors (not busbar and SOT-227 packages as was the norm then).

* A double-side, 4oz PCB spiral instead of a primary coil and mass-produced, inductance-controlled secondaries which made the design extremely repeatable. The low Q of the resonator also reduced the effects of detuning and mitigated overcurrent risks - in practice, we never heard of a single overcurrent failure and only had failures due to user error.

== The files ==

This repo does not quite contain everything, but should be enough information to reconstruct the project from scratch:

* 'PCB Files' contains EAGLE 6.5.0-compatible board files: Driver/ is the main driver, Resonator/ is the spiral resonator and all-important shield board, SD Interrupter/ is the interrupter, and Chassis/ is the optional side panels (which reduce the Q of the system but make it generally safer to handle)

* 'Interrupter Firmware' contains ATMEGA 328 code for the SD card interrupter. ATMEGAs are really old at this point, but the oneTesla interrupter is an extremely well-tested piece of code that has run coils from 100W to 10KW and never once failed, so it's worth taking a look at

* 'Music' contains converted MIDI files (the converter and source code are in the Interrupter Fimrware folder) that are tested to sound good on DRSSTC's. We put in real work to hand-edit the songs!

* 'Key Mechanical' contains the STEP file for the heatsink (you'll need this to drill the holes) and the horrific mess that was the PMMA end caps, because cheap commercial 3D printing wasn't a thing back then. The end caps are SW2025 files, but you probably don't want to use the design anyway.

* 'BoMs and Docs' contains a bunch of internal docs that together formed the supply chain for the kit, plus some publicly available documentation.

== Notes ==

Industrial Fiberoptics did a die change on the IF-D95T receiver which made them more noise susceptible sometime in 2016. You'll either need to find NOS receivers, augment the area around the receiver with additional shielding, or, most reasonably, switch to another model of receiver.

The most challenging part of building this project will be the secondaries. The specs are on one of the BoMs, but the secondaries were vendor-captive because they were really process sensitive. We used to order them from https://www.buckeyeelectrical.com/coil-winding, but it is unclear if they are still in the business of building these coils. I think for low volume, you could probably lubricate them with some cash to get it to happen.

Can you buy cheap toroids now? I'm not sure. WOTECH (https://www.wo-tech.com.cn/product/metal-spinning-parts.html?pageid=1) still has the mandrels for ours though, reach out and ask for Diana or Vivian.

The LV transformers are OOS for sure, but they are a standard (EI30) form factor. We got ours from some nondescript Chinese vendor in trays of 1000 for about a dollar each.

== License ==

All files in this repository are released under the public domain. This supersedes any previous licensing terms. 

==LEGAL DISCLAIMER==

Disclaimer of Warranty.
THERE IS NO WARRANTY FOR THE DESIGNS, SOURCE CODE, APPLICATIONS, EXECUTABLES OR OTHER FILES (COLLECTIVELY, 'FILES') PROVIDED HEREIN, TO THE EXTENT PERMITTED BY APPLICABLE LAW. EXCEPT WHEN OTHERWISE STATED IN WRITING THE COPYRIGHT HOLDERS AND/OR OTHER PARTIES PROVIDE THE FILES “AS IS” WITHOUT WARRANTY OF ANY KIND, EITHER EXPRESSED OR IMPLIED, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE. THE ENTIRE RISK AS TO THE QUALITY AND PERFORMANCE OF THE FILES IS WITH YOU. SHOULD THE FILES PROVE DEFECTIVE, YOU ASSUME THE COST OF ALL NECESSARY SERVICING, REPAIR OR CORRECTION.

Limitation of Liability.
IN NO EVENT UNLESS REQUIRED BY APPLICABLE LAW OR AGREED TO IN WRITING WILL ANY COPYRIGHT HOLDER, OR ANY OTHER PARTY WHO MODIFIES AND/OR CONVEYS THE FILES AS PERMITTED ABOVE, BE LIABLE TO YOU FOR DAMAGES, INCLUDING ANY GENERAL, SPECIAL, INCIDENTAL OR CONSEQUENTIAL DAMAGES ARISING OUT OF THE USE OR INABILITY TO USE THE FILES (INCLUDING BUT NOT LIMITED TO LOSS OF DATA OR DATA BEING RENDERED INACCURATE OR LOSSES SUSTAINED BY YOU OR THIRD PARTIES OR A FAILURE OF THE PROGRAM TO OPERATE WITH ANY OTHER PROGRAMS), EVEN IF SUCH HOLDER OR OTHER PARTY HAS BEEN ADVISED OF THE POSSIBILITY OF SUCH DAMAGES.

If the disclaimer of warranty and limitation of liability provided above cannot be given local legal effect according to their terms, reviewing courts shall apply local law that most closely approximates an absolute waiver of all civil liability in connection with the Program, unless a warranty or assumption of liability accompanies a copy of the Files in return for a fee.
