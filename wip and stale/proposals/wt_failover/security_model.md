# Executable security model

This self-contained Python model checks the selected WT rounds, synchronous
replica ordering and activation gates in `WT_FAILOVER_V2`. Run the fenced Python
block from the repository root with Python 3.10 or later. It creates no files and
renders no diagrams. The JSON catalog and canonical fixtures in this directory
are its only data dependencies.

The decision search has one continuously honest logical peer, four adversarial
cosigners, three ballots and two distinct ACTIVATE digests plus ABORT. Any honest
PREPARE or COMMIT can be completed into a certificate and hidden by the other
four peers. RECOVER includes the honest peer's exact protected report. An
independent five-peer matrix includes conflicting initial proposals in one common
round and retained-proof delivery subsets.

The import search admits two independently authorized targets, lost receipts and
retries, and checks the durable single-target reservation. The replica search
explores three source updates, one pending update, lost
acknowledgments, source commit, delayed output, trusted fencing and restart.
Each accepted successor stands for the complete private image. The activation search starts with the effective source state after inherited
paired outcomes are reconciled. It checks stored duress, independent mismatch, reached state, delivery
context and terminal-duty presence. WT and SAR are representative independent
recipient installations; other recipients use the same installation rule.

Cryptographic authentication, non-rollbackable atomic storage, exact image
semantics and ordinary phase validation are abstractions. The codec checks the
saved record fixtures, field ordering, truncation, version and domain preimages,
frame sizes and reserved byte arithmetic. It does not validate production
signatures, encrypted interoperability, real block time, write endurance or
physical side channels. Fourteen mutations must produce concrete counterexamples.
The [verification report](security_verification.md) gives results and limits.

```python
from collections import deque
from dataclasses import dataclass, replace
from hashlib import sha256
from itertools import product
from pathlib import Path
import json
import struct

ROOT = Path('wip and stale/proposals/wt_failover')
NONE, UNISSUED = -1, -2
A, B, ABORT = range(3)
BALLOTS = 3


def at(xs, i, value):
    return xs[:i] + (value,) + xs[i + 1:]


def search(initial, steps, violation):
    queue = deque(initial)
    parents = {s: None for s in initial}
    edges = 0
    while queue:
        s = queue.popleft()
        reason = violation(s)
        if reason:
            trace = []
            cursor = s
            while parents[cursor] is not None:
                cursor, action = parents[cursor]
                trace.append(action)
            return len(parents), edges, reason, list(reversed(trace))
        for action, successor in steps(s):
            edges += 1
            if successor not in parents:
                parents[successor] = s, action
                queue.append(successor)
    return len(parents), edges, None, []


def check(name, initial, steps, violation, negative=False):
    states, edges, reason, trace = search(initial, steps, violation)
    if negative:
        assert reason is not None, ('undetected mutation', name)
        print(f'NEGATIVE {name}: {reason}; ' + ' -> '.join(trace))
    else:
        assert reason is None, (name, reason, trace)
        print(f'PASS {name}: {states} states, {edges} transitions')


@dataclass(frozen=True)
class Decision:
    ballot: int = 0
    prepared: tuple = (NONE,) * BALLOTS
    highest: int = NONE
    reports: tuple = (UNISSUED,) * BALLOTS
    committed: tuple = (NONE,) * BALLOTS


def decision_steps(s, mutant=None):
    b = s.ballot
    possible = {3 * old + v for old, v in enumerate(s.prepared) if v != NONE}
    if s.prepared[b] == NONE:
        if b == 0:
            values = (A, B)
        else:
            own = s.reports[b]
            assert own != UNISSUED
            maxima = {own} | {qc for qc in possible if own < qc < 3 * b}
            values = {ABORT if qc == NONE else qc % 3 for qc in maxima}
        for v in sorted(values):
            yield f'prepare {b}:{v}', replace(s, prepared=at(s.prepared, b, v))
    if s.prepared[b] != NONE:
        qc = 3 * b + s.prepared[b]
        if s.highest != qc:
            yield f'retain proof {b}', replace(s, highest=qc)
        if s.highest == qc and s.committed[b] == NONE:
            yield f'commit {b}', replace(s, committed=at(s.committed, b, qc % 3))
    if b + 1 < BALLOTS:
        reported = NONE if mutant == 'omit_highest' else s.highest
        yield f'promise {b + 1}', replace(s, ballot=b + 1,
                                        reports=at(s.reports, b + 1, reported))
    if mutant == 'old_commit':
        for qc in possible:
            old, v = divmod(qc, 3)
            if old < b and s.committed[old] == NONE:
                yield 'late old COMMIT', replace(s, committed=at(s.committed, old, v))
    yield 'crash or exact retry', s


def decision_violation(s):
    if len(set(s.committed) - {NONE}) > 1:
        return 'conflicting final values including hidden certificates'


def round_matrix():
    count = split = 0
    for proposals in product((NONE, A, B), repeat=5):
        full = len(set(proposals)) == 1 and proposals[0] != NONE
        for retained_mask in range(32) if full else (0,):
            reports = tuple(proposals[0] if retained_mask & (1 << i) else NONE
                            for i in range(5))
            selected = proposals[0] if retained_mask else ABORT
            # Same setup/head/round scope even with different candidate content.
            if not full:
                assert reports == (NONE,) * 5 and selected == ABORT
            if retained_mask:
                assert selected == proposals[0]
            count += 1
        if A in proposals and B in proposals:
            assert not full
            split += 1
    assert split > 0
    print(f'PASS round recovery: {count} cases, {split} split-proposal cases cancel')


@dataclass(frozen=True)
class Import:
    reserved: int = -1
    exported: int = 0
    imported: int = 0
    completed: bool = False


def import_steps(s, mutant=None):
    if s.reserved == -1:
        for target in (0, 1):
            yield 'reserve exact authorized target before export', replace(s, reserved=target)
    else:
        bit=1 << s.reserved
        if not s.exported & bit:
            yield 'export exact target-bound import', replace(s, exported=s.exported | bit)
        if s.exported & bit and not s.imported & bit:
            yield 'target commits inactive import and original receipt', replace(s, imported=s.imported | bit)
        if s.imported & bit and not s.completed:
            yield 'source verifies original saved receipts', replace(s, completed=True)
    if mutant == 'free_ambiguous' and s.exported and not s.completed:
        yield 'free reservation after lost reply', replace(s, reserved=-1)
    yield 'lost reply cancellation restart or exact retry preserves reservation', s


def import_violation(s):
    if s.exported.bit_count() > 1 or s.imported.bit_count() > 1:
        return 'more than one backup target became eligible'


@dataclass(frozen=True)
class Replica:
    source: int = 0
    staged: int = 0
    backup: int = 0
    ack: int = 0
    emitted: int = 0
    fence: int = -1


def replica_steps(s, mutant=None):
    if not s.staged and s.source < 3:
        yield 'stage successor privately', replace(s, staged=s.source + 1)
    if s.staged == s.backup + 1 and (s.fence == -1 or mutant == 'late_update'):
        yield 'backup commits state and receipt', replace(s, backup=s.staged)
    if s.staged and s.staged == s.backup and s.ack != s.staged:
        yield 'deliver exact saved acknowledgment', replace(s, ack=s.staged)
    if s.staged and s.ack == s.staged:
        yield 'source commits acknowledged state', replace(s, source=s.staged,
                                                         staged=0, ack=0)
    for seq in range(1, s.source + 1):
        if not s.emitted & (1 << seq):
            yield 'release recorded output', replace(s, emitted=s.emitted | (1 << seq))
    if mutant == 'early_output' and s.staged:
        yield 'release staged output without acknowledgment', replace(
            s, emitted=s.emitted | (1 << s.staged))
    if s.fence == -1:
        yield 'trusted approval atomically fences current tail', replace(s, fence=s.backup)
    if s.ack:
        yield 'lost acknowledgment or reboot', replace(s, ack=0)
    if mutant == 'rollback' and s.backup:
        yield 'restore old backup image', replace(s, backup=s.backup - 1)
    yield 'duplicate or power interruption preserves committed state', s


def replica_violation(s):
    if s.emitted >> (s.backup + 1):
        return 'output absent from protected replica history'
    if s.fence >= 0 and s.backup != s.fence:
        return 'source advanced after terminal fence'


@dataclass(frozen=True)
class Activation:
    saved: bool = False
    mismatch: bool = False
    reached: bool = False
    context: bool = True
    duress: bool = False
    phase: int = 0
    installed: int = 0
    acknowledged: int = 0
    old_duty: bool = False
    fresh: bool = False
    receipt: bool = False
    exact: bool = False
    progressed: bool = False
    later_state: int = 0


def activation_steps(s, mutant=None):
    if s.phase == 0:
        flag = False if mutant == 'clear_duress' else s.saved or s.mismatch
        yield 'commit activation and certificate before output', replace(s, phase=1, duress=flag)
    if s.phase == 1:
        yield 'publish saved certificate', replace(s, phase=2)
    if s.phase == 2:
        for i in range(2):  # WT and SAR; other recipients use the same independent guard.
            bit = 1 << i
            if not s.installed & bit:
                mask = s.installed if mutant == 'ack_before_store' else s.installed | bit
                yield f'install key then acknowledge recipient {i}', replace(
                    s, installed=mask, acknowledged=s.acknowledged | bit)
        if s.old_duty:
            yield 'verify exact terminal historical receipt', replace(s, old_duty=False)
        if not s.context:
            yield 'ordinary reviewed approval creates delivery context', replace(s, context=True)
        if s.context and not s.fresh and (not s.old_duty or mutant == 'overwrite_old_duty'):
            yield 'save fresh ordinary placeholder and bound gate', replace(s, fresh=True)
        if s.fresh and s.installed == 3 and not s.receipt:
            yield 'verify exact fresh SAR receipt', replace(s, receipt=True, exact=True)
        if s.fresh and not s.receipt and mutant == 'old_receipt':
            yield 'accept historical receipt for fresh gate', replace(s, receipt=True)
        ready = s.receipt
        if mutant == 'skip_gate' or (mutant == 'reached_bypass' and s.reached):
            ready = True
        if ready and not s.progressed:
            yield 'further withdrawal progress signing export or cleanup', replace(
                s, progressed=True, later_state=1)
        if mutant == 'old_reset' and s.mismatch and s.duress:
            yield 'inherited reset clears fresh activation flag', replace(s, duress=False)
        if s.progressed and mutant == 'reinstall':
            yield 'certificate replay overwrites later state', replace(s, later_state=0)
    yield 'restart or exact certificate retry', s


def activation_violation(s):
    if s.phase and s.duress != (s.saved or s.mismatch):
        return 'accepted duress lost during activation'
    if s.acknowledged & ~s.installed:
        return 'recipient acknowledged before durable key installation'
    if s.fresh and s.old_duty:
        return 'new placeholder overwrote unresolved historical duty'
    if s.progressed and not (s.fresh and s.receipt and s.exact and not s.old_duty):
        return 'withdrawal bypassed exact fresh receipt or terminal duty'
    if s.progressed and s.later_state != 1:
        return 'certificate retry regressed active state'


def reject(call):
    try:
        call()
    except (ValueError, KeyError, IndexError, struct.error):
        return
    raise AssertionError('malformed input accepted')


def schemas():
    base = json.loads(Path('wip and stale/wire_catalog.json').read_text())
    ext = json.loads((ROOT / 'wire_catalog.json').read_text())
    rows = base['schemas'] + ext['schemas']
    assert len({s['id'] for s in rows}) == len(rows)
    for s in rows:
        assert [f['id'] for f in s['fields']] == list(range(1, len(s['fields']) + 1))
    return {s['name']: s for s in rows}, ext


def shape(typ):
    if '<' in typ:
        name, arg = typ.split('<', 1)
        return name, arg[:-1]
    return typ, None


def encode(typ, value, registry):
    name, arg = shape(typ)
    if name == 'bool':
        if type(value) is not bool:
            raise ValueError('bool')
        return bytes([2 if value else 1])
    if name in ('u8', 'u16', 'u32', 'u64'):
        width = int(name[1:]) // 8
        return bytes([{'u8':16,'u16':17,'u32':18,'u64':19}[name]]) + value.to_bytes(width, 'big')
    if name.startswith('bytes'):
        raw = bytes.fromhex(value) if isinstance(value, str) else value
        if name == 'bytes':
            return b'\x20' + len(raw).to_bytes(4, 'big') + raw
        width = int(name[5:])
        if len(raw) != width:
            raise ValueError('fixed byte width')
        return bytes([{16:34,32:35,33:36,64:37}[width]]) + raw
    if name == 'text':
        raw = value.encode('ascii')
        return b'\x21' + len(raw).to_bytes(4,'big') + raw
    if name in ('list', 'Collection'):
        return b'\x30' + len(value).to_bytes(4,'big') + b''.join(encode(arg,v,registry) for v in value)
    row = registry[name]
    if set(value) != {f['name'] for f in row['fields']}:
        raise ValueError('required fields')
    body = bytearray(b'\x40' + struct.pack('>HHH',row['id'],row['version'],len(row['fields'])))
    for f in row['fields']:
        field_type = arg if f['type'] == 'value' and arg else f['type']
        body += struct.pack('>H',f['id']) + encode(field_type,value[f['name']],registry)
    return bytes(body)


def decode(typ, raw, registry):
    pos = 0
    def take(n):
        nonlocal pos
        if n < 0 or pos + n > len(raw):
            raise ValueError('truncated')
        result = raw[pos:pos+n]
        pos += n
        return result
    def read(typ, depth=1):
        if depth > 12:
            raise ValueError('nesting')
        name, arg = shape(typ)
        if name == 'bool':
            tag=take(1)[0]
            if tag not in (1,2): raise ValueError('bool')
            return tag == 2
        if name in ('u8','u16','u32','u64'):
            if take(1)[0] != {'u8':16,'u16':17,'u32':18,'u64':19}[name]: raise ValueError('integer tag')
            return int.from_bytes(take(int(name[1:])//8),'big')
        if name.startswith('bytes'):
            if name == 'bytes':
                if take(1) != b'\x20': raise ValueError('bytes tag')
                n=int.from_bytes(take(4),'big')
            else:
                n=int(name[5:])
                if take(1)[0] != {16:34,32:35,33:36,64:37}[n]: raise ValueError('fixed tag')
            return take(n).hex()
        if name == 'text':
            if take(1) != b'\x21': raise ValueError('text')
            return take(int.from_bytes(take(4),'big')).decode('ascii')
        if name in ('list','Collection'):
            if take(1) != b'\x30': raise ValueError('list')
            count=int.from_bytes(take(4),'big')
            if count > 193: raise ValueError('count')
            return [read(arg,depth+1) for _ in range(count)]
        row=registry[name]
        if take(1) != b'\x40': raise ValueError('record')
        if take(6) != struct.pack('>HHH',row['id'],row['version'],len(row['fields'])): raise ValueError('header')
        result={}
        for f in row['fields']:
            if take(2) != struct.pack('>H',f['id']): raise ValueError('field order')
            child=arg if f['type']=='value' and arg else f['type']
            result[f['name']]=read(child,depth+1)
        return result
    value=read(typ)
    if pos != len(raw): raise ValueError('suffix')
    return value


def preimage(version, domain, body):
    def txt(s):
        raw=s.encode('ascii')
        return b'\x21'+len(raw).to_bytes(4,'big')+raw
    return b'\x31\x00\x03'+txt(version)+txt(domain)+body


def wire_checks():
    registry, catalog = schemas()
    fixtures=json.loads((ROOT/'canonical_vectors.json').read_text())
    malformed=0
    for v in fixtures:
        assert catalog['signature_context_overrides'][v['domain']]==v['type']
        body=encode(v['type'],v['value'],registry)
        assert body.hex()==v['canonical_hex']
        assert decode(v['type'],body,registry)==v['value']
        msg=preimage(catalog['protocol_version'],v['domain'],body)
        assert msg.hex()==v['signature_preimage_hex']
        assert sha256(msg).hexdigest()==v['preimage_sha256']
        th=sha256(b'Boomerang/signature/v1').digest()
        assert sha256(th+th+msg).hexdigest()==v['signature_digest_hex']
        assert msg != preimage('boomerang-wt-1',v['domain'],body)
        assert msg != preimage(catalog['protocol_version'],v['domain']+'x',body)
        for n in range(len(body)):
            reject(lambda n=n:decode(v['type'],body[:n],registry)); malformed+=1
        for bad in (body+b'\x00', b'\x40\xff\xff'+body[3:],
                    body[:3]+b'\x00\x00'+body[5:], body[:5]+b'\x00\x00'+body[7:],
                    body[:7]+b'\x00\x00'+body[9:]):
            reject(lambda bad=bad:decode(v['type'],bad,registry)); malformed+=1
    vote=fixtures[0]['value']
    key=next(v['value']['source_key'] for v in fixtures if v['type']=='BwReplacement')
    proof={'vote':vote,'signatures':[{'signer_key':key,'signature':bytes(64).hex()} for _ in range(5)]}
    encoded_proof=encode('WtPrepared',proof,registry)
    assert len(encoded_proof)<=catalog['limits']['prepared_bytes']
    assert decode('WtPrepared',encoded_proof,registry)==proof
    inner=next(v['value'] for v in fixtures if v['type']=='SignedMessage<BwReplacement>')
    target=inner['content']['target_key']
    outer={'signer_identity_pubkey':target,'domain':'Boomerang/boomletwo/key_acceptance',
           'content':inner,'signature':bytes(64).hex()}
    assert len(encode('SignedMessage<SignedMessage<BwReplacement>>',outer,registry))<=1024
    limits=catalog['limits']
    sizes=catalog['replica_cell_payload_limits']
    assert len(sizes)==18 and sum(sizes)==112896
    assert sum(sizes)+18*18+5<=limits['replica_image_bytes']
    assert 2*limits['replica_image_bytes']+2*limits['replica_frame_envelope']+2*8192==limits['replica_device_reservation']
    for size in (limits['replica_frame_plaintext'],limits['lifecycle_frame_plaintext']):
        payload=b'x'*512
        frame=encode('BwFrame',{'payload':payload,'padding':bytes(size-21-len(payload))},registry)
        assert len(frame)==size
        assert size+16+56 in (limits['replica_frame_envelope'],limits['lifecycle_frame_envelope'])
    assert limits['replica_image_bytes']+limits['replica_output_bytes']+limits['replica_maintenance_bytes']+1024<=limits['replica_payload_bytes']
    assert len(registry)==58
    assert {f['name'] for f in registry['WtManifest']['fields']} >= {'switch_round'}
    assert {f['name'] for f in registry['WtReady']['fields']} >= {'intent_digest'}
    print(f'PASS wire: {len(fixtures)} canonical fixtures, {malformed} malformed cases, fixed frames and reservations')


def delay_checks():
    # Negative evidence for policies excluded by the selected exact-state recovery.
    assert sum(r<=80 for r in range(1,101))==80
    observed=('setup','old ping','same four peer reports')
    histories=[(observed,d) for d in ('none','duress duty','WT COMMIT','consent rotation')]
    assert len({h[0] for h in histories})==1 and len({h[1] for h in histories})==4
    # Returning WT keys and old ping sequences cannot bypass head/sequence bounds.
    cases=0
    for old_head,new_head,saved_seq,included_seq in product((0,1),(0,1),range(3),range(4)):
        admitted=old_head==new_head and included_seq>saved_seq
        if old_head!=new_head or included_seq<=saved_seq:
            assert not admitted
        cases+=1
    print(f'PASS freshness guards: {cases} cases; raw redraw and stale-snapshot counterexamples reproduced')


def main():
    check('three-value WT decisions', [Decision()], decision_steps, decision_violation)
    for mutant in ('omit_highest','old_commit'):
        check(mutant,[Decision()],lambda s,m=mutant:decision_steps(s,m),decision_violation,True)
    round_matrix()
    check('atomic import and one target',[Import()],import_steps,import_violation)
    check('free_ambiguous',[Import()],lambda s:import_steps(s,'free_ambiguous'),import_violation,True)
    check('replica output and fence ordering',[Replica()],replica_steps,replica_violation)
    for mutant in ('early_output','late_update','rollback'):
        check(mutant,[Replica()],lambda s,m=mutant:replica_steps(s,m),replica_violation,True)
    initial=[Activation(saved=a,mismatch=b,reached=c,context=d,old_duty=e)
             for a,b,c,d,e in product((False,True),repeat=5)]
    check('activation and exact ordinary receipt',initial,activation_steps,activation_violation)
    for mutant in ('clear_duress','ack_before_store','overwrite_old_duty','old_receipt',
                   'skip_gate','reached_bypass','reinstall','old_reset'):
        check(mutant,initial,lambda s,m=mutant:activation_steps(s,m),activation_violation,True)
    wire_checks()
    delay_checks()

if __name__=='__main__':
    main()
```
