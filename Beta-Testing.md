# Beta Testing Guide

Thank you for helping test cidrly! Your feedback is invaluable in making this tool better.

## Current Status

**Version**: 0.1.x (Initial Development)
**Status**: Beta - API may change based on feedback

cidrly is actively being developed and refined. The core functionality is stable, but we're gathering feedback to improve the user experience and identify edge cases.

## What to Test

### Core Functionality

1. **Network Plan Creation**
   - Creating new plans with custom names
   - Setting base IP addresses
   - Default plan initialization

2. **Subnet Management**
   - Adding subnets with names, VLANs, and device counts
   - Editing existing subnets
   - Deleting subnets
   - Navigation between subnets

3. **Network Calculation**
   - VLSM optimization (Largest First allocation)
   - 50% capacity planning rule (device count doubling)
   - Supernet calculation
   - IP address allocation
   - Subnet mask determination

4. **File Operations**
   - Saving plans to JSON
   - Loading saved plans
   - File picker UI
   - Custom file path input
   - Error handling for invalid files

5. **User Interface**
   - Interactive dashboard responsiveness
   - Keyboard shortcuts (↑/↓, k/j, i, a, e, x, c, s, l, b, q)
   - Dialog interactions
   - Notification system
   - Header/footer display
   - Table rendering

### Edge Cases to Test

1. **Input Validation**
   - Invalid IP addresses
   - Out-of-range VLAN IDs (valid: 1-4094)
   - Zero or negative device counts
   - Very large device counts (>65000)
   - Special characters in subnet names

2. **File System**
   - Save to non-existent directories
   - Load from invalid file paths
   - Files with incorrect permissions
   - Corrupted JSON files
   - Very long file names

3. **Network Calculations**
   - Single subnet plans
   - Many subnets (10+)
   - Subnets requiring large address spaces
   - Base IPs at network boundaries
   - Exhausting available address space

4. **Terminal Compatibility**
   - Different terminal emulators
   - Various color schemes (light/dark backgrounds)
   - Small terminal sizes
   - Window resizing during use

## How to Test

### Installation Methods

Test both installation methods:

**NPM**:
```bash
npm install -g cidrly
cidrly
```

**Homebrew** (macOS/Linux):
```bash
brew tap chuckycastle/cidrly
brew install cidrly
cidrly
```

### Testing Workflow

1. **Basic Workflow Test**:
   ```bash
   cidrly
   # Press 'a' to add subnet
   # Enter: "Office", "10", "50"
   # Press 'c' to calculate
   # Press 's' to save
   # Press 'l' to load
   # Press 'q' to quit
   ```

2. **CLI Commands Test**:
   ```bash
   cidrly create --name="Test Network"
   cidrly add --name="Subnet1" --vlan=10 --devices=25
   cidrly calculate
   cidrly view
   cidrly save --file=test-plan.json
   cidrly load --file=test-plan.json
   ```

3. **Stress Test**:
   - Create 10+ subnets
   - Use very large device counts (10000+)
   - Rapidly add/delete subnets
   - Switch between views quickly

## Known Limitations

### Current Limitations

1. **Terminal UI Constraints**
   - No true transparency or z-index layering
   - Conditional rendering used for overlays
   - Background color detection not supported

2. **File System**
   - Plans saved to `~/cidrly/saved-plans/` by default
   - No automatic backup or versioning
   - Export formats: YAML, CSV, PDF (v0.3.0+)

3. **Network Planning**
   - IPv4 only (IPv6 not supported)
   - Contiguous address allocation only
   - No subnet overlap detection
   - No device name assignment

4. **Installation**
   - Requires Node.js 24+ for npm installation
   - Homebrew formula builds from source
   - No Windows native installer (WSL recommended)

### Not Yet Implemented

- Export to network diagram formats
- Integration with network devices
- Cloud synchronization
- Multi-user collaboration
- IPv6 support
- Advanced IP addressing (CIDR supernetting beyond basics)

## Reporting Issues

### Before Reporting

1. **Check existing issues**: https://github.com/chuckycastle/cidrly/issues
2. **Verify it's reproducible**: Try to reproduce the bug
3. **Check version**: Run `cidrly --version` or `npm list -g cidrly`

### Bug Report Template

When reporting bugs, include:

```markdown
**Description**
Clear description of the issue

**Steps to Reproduce**
1. Start cidrly
2. Press 'a' to add subnet
3. Enter invalid VLAN ID: "9999"
4. See error

**Expected Behavior**
Should show validation error message

**Actual Behavior**
Application crashes

**Environment**
- cidrly version: 0.1.2
- Node version: 20.15.0
- OS: macOS 14.5
- Terminal: iTerm2 3.5.0
- Installation method: npm

**Additional Context**
Screenshots, error messages, logs
```

### Feature Requests

For feature requests, include:

- **Use case**: Why is this feature needed?
- **Proposed solution**: How should it work?
- **Alternatives**: What alternatives have you considered?
- **Priority**: How important is this to you?

## Providing Feedback

### What We're Looking For

1. **Usability Issues**
   - Confusing workflows
   - Unclear error messages
   - Missing keyboard shortcuts
   - Unexpected behavior

2. **Feature Gaps**
   - Missing functionality you need
   - Export format requests
   - Integration ideas

3. **Performance Problems**
   - Slow operations
   - High memory usage
   - UI lag or freezing

4. **Documentation Issues**
   - Unclear instructions
   - Missing examples
   - Out-of-date information

### Feedback Channels

- **GitHub Issues**: https://github.com/chuckycastle/cidrly/issues
- **GitHub Discussions**: For questions and ideas
- **Pull Requests**: Code contributions welcome!

## Testing Checklist

Use this checklist to guide your testing:

### Installation
- [ ] Install via npm works
- [ ] Install via Homebrew works
- [ ] Uninstall and reinstall works
- [ ] Version command works (`cidrly --version`)

### Basic Operations
- [ ] Create new network plan
- [ ] Add subnets successfully
- [ ] Edit existing subnets
- [ ] Delete subnets
- [ ] Calculate network plan
- [ ] View calculation results

### File Operations
- [ ] Save plan to default location
- [ ] Save plan to custom location
- [ ] Load existing plan
- [ ] Handle missing files gracefully
- [ ] Handle corrupted JSON gracefully

### User Interface
- [ ] All keyboard shortcuts work
- [ ] Navigation is intuitive
- [ ] Notifications appear correctly
- [ ] Dialogs display properly
- [ ] Help text is clear

### Edge Cases
- [ ] Invalid IP addresses rejected
- [ ] Out-of-range VLANs rejected
- [ ] Negative device counts rejected
- [ ] Empty subnet names rejected
- [ ] File path security validated

## Beta Testing Rewards

While cidrly is free and open-source, we appreciate your help:

- **Recognition**: Beta testers will be thanked in release notes
- **Influence**: Your feedback shapes the roadmap
- **Early Access**: Test new features before public release
- **Learning**: Great opportunity to see a CLI tool development process

## Roadmap

### Planned for v0.2.0

- [ ] Export to CSV format
- [ ] Export to PDF reports
- [ ] Improved error messages
- [ ] More validation rules
- [ ] Performance optimizations

### Planned for v0.3.0

- [ ] Network diagram generation
- [ ] Theme customization
- [ ] Plugin system
- [ ] Cloud backup (optional)

### Future Considerations

- [ ] IPv6 support
- [ ] API mode for programmatic access
- [ ] Web interface
- [ ] Integration with network management tools

## FAQ

**Q: Is my data private?**
A: Yes, cidrly runs entirely on your local machine. No data is sent to external servers.

**Q: Can I use cidrly in production?**
A: cidrly is in beta (v0.x.x), meaning the API may change. Use for production planning is fine, but expect potential breaking changes in updates.

**Q: How often are updates released?**
A: We aim for a patch release every 1-2 weeks during active development, with minor versions monthly.

**Q: Can I contribute code?**
A: Yes! See the [Contributing Guide](Contributing) for details.

**Q: What happens to my saved plans when I update?**
A: Saved plans are in JSON format and stored separately. They should remain compatible across updates, but we'll announce any breaking changes.

## Thank You!

Your participation in beta testing helps make cidrly better for everyone. Every bug report, feature request, and piece of feedback is valuable.

Happy testing! 🚀
