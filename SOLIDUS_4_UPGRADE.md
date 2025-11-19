# Solidus 4.x Compatibility Upgrade

## Changes Made

### 1. Updated `solidus_paystack.gemspec`

#### Ruby Version
- **Before**: `~> 2.5`
- **After**: `>= 3.0`
- **Reason**: Solidus 4.0+ requires Ruby 3.0+

#### Dependencies Updated
```ruby
# solidus_core - Removed upper bound constraint
- spec.add_dependency 'solidus_core', ['>= 2.0.0', '< 4']
+ spec.add_dependency 'solidus_core', '>= 2.0.0'

# solidus_support - Updated to latest version
- spec.add_dependency 'solidus_support', '~> 0.5'
+ spec.add_dependency 'solidus_support', '~> 0.11'

# httparty - Relaxed version constraint
- spec.add_dependency 'httparty', '~> 0.18.1'
+ spec.add_dependency 'httparty', '~> 0.18'

# Added rails-controller-testing for test compatibility
+ spec.add_development_dependency 'rails-controller-testing'
```

### 2. Updated Version
- **File**: `lib/solidus_paystack/version.rb`
- **Before**: `0.0.1`
- **After**: `1.0.0`
- **Reason**: Major version bump to indicate Solidus 4.x support

## Next Steps

### Phase 1: Bundle Install ✅ (Ready to run)
```bash
cd /home/dankuta/Deving/webprojs/wholeandworthy/solidus_paystack
bundle install
```

**Expected**: Should install successfully with Solidus 4.x

### Phase 2: Run Test Suite
```bash
bundle exec rspec
```

**Expected Issues to Watch For**:
1. Deprecation warnings about changed APIs
2. Test failures due to Solidus 4.x changes
3. Controller test issues (hence we added rails-controller-testing)

### Phase 3: Fix Common Solidus 4.x Issues

#### Potential Changes Needed:

1. **Payment State Machine**
   - Solidus 4.x may have updated payment states
   - Check: `app/models/solidus_paystack/gateway.rb`

2. **Checkout Flow**
   - Verify checkout step integration still works
   - Check: `app/decorators/` files

3. **Admin Interface**
   - Admin UI may need updates for new Solidus Admin
   - Check: `app/views/` files

4. **API Changes**
   - ActiveModelSerializers compatibility
   - Check: `app/serializers/` files

### Phase 4: Test in Your Solidus App

Once tests pass, integrate into your main app:

```ruby
# In www-solidus/Gemfile
gem 'solidus_paystack', path: '../solidus_paystack'
```

Then:
```bash
cd /home/dankuta/Deving/webprojs/wholeandworthy/www-solidus
bundle install
bin/rails generate solidus_paystack:install
bin/rails db:migrate
```

### Phase 5: Manual Testing Checklist

- [ ] Configure Paystack API keys in admin
- [ ] Create test order
- [ ] Test payment authorization
- [ ] Test payment capture
- [ ] Test payment refund
- [ ] Test webhook handling
- [ ] Test error scenarios

## Files to Review

### Critical Files (Most likely to need updates):
1. `app/models/solidus_paystack/gateway.rb` - Core payment logic
2. `app/controllers/solidus_paystack/webhooks_controller.rb` - Webhook handling
3. `app/decorators/` - Solidus model extensions
4. `spec/` - Test suite

### Reference Documentation:
- [Solidus 4.0 Upgrade Guide](https://guides.solidus.io/4.0/upgrading-solidus/v4.0/)
- [Solidus Payment Guide](https://guides.solidus.io/advanced-solidus/payments-and-refunds/)
- [Paystack API Docs](https://paystack.com/docs/api/)

## Troubleshooting

### If Bundle Install Fails:
1. Check Ruby version: `ruby -v` (should be >= 3.0)
2. Update bundler: `gem install bundler`
3. Clear cache: `bundle clean --force`

### If Tests Fail:
1. Read error messages carefully
2. Check for deprecation warnings
3. Update code to use new Solidus 4.x APIs
4. Refer to Solidus upgrade guide

### If Integration Fails:
1. Check Rails logs for errors
2. Verify database migrations ran
3. Check Paystack API credentials
4. Test webhook endpoint accessibility

## Git Workflow

Recommended branch strategy:
```bash
git checkout -b solidus-4-compatibility
git add .
git commit -m "Update for Solidus 4.x compatibility

- Remove upper bound on solidus_core dependency
- Update solidus_support to ~> 0.11
- Bump Ruby requirement to >= 3.0
- Update version to 1.0.0
- Add rails-controller-testing for test compatibility"
```

## Community Contribution

Once stable:
1. Push to your fork
2. Open PR to original repo: https://github.com/JuliusNM/solidus_paystack
3. Share in Solidus Slack/community

## Status

- [x] Phase 1: Fork and Setup
- [x] Phase 2: Update Dependencies
- [ ] Phase 3: Bundle Install
- [ ] Phase 4: Fix Test Suite
- [ ] Phase 5: Integration Testing
- [ ] Phase 6: Production Testing

---

**Last Updated**: November 4, 2025
**Solidus Version**: 4.6.1
**Rails Version**: 8.0.4
**Ruby Version**: 3.4.7
